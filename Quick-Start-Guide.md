# How to define your first aplib test

First, we set up a Unity scene that we can use for writing an aplib test.

1. Create a test scene called `FirstTestScene`. Add this scene to the build settings, by pressing ctrl+shift+b (on Windows), or by going to File → Build Settings, then press ‘Add Open Scenes’, once added, you can close the build settings window.
2. Add a `Player` GameObject and a `Target` GameObject to your scene. Make sure you add these as objects you can see. For example, create a cube as the `Player` object and a sphere as the `Target` object. Then move them away from each other, but make sure they stay visible within the camera view for the best result.

Now we set up a test assembly and our first test script!

1. Head to [the repository of our Unity Package for aplib](https://github.com/team-zomsa/Aplib-Unity-Package) and follow the instructions there to install aplib.net within your Unity project, if you have not done so yet.
2. Then, open the Unity Test Runner window (Window > General > Test Runner), and open the PlayMode tests tab. Click on the big button asking you to create a new assembly folder for the tests.
3. To create a new test, right-click on the tests folder you just created, and click on Create > Testing > Test-script. Now, this will import a test template. We will adjust this template. You can also create a new test script by opening the tests folder and rightclicking outside the asmdef file and creating a test script, or by clicking the plus button.
4. Replace the contents of the test script we just created with the following:

```csharp
using Aplib.Core;
using Aplib.Core.Belief.Beliefs;
using Aplib.Core.Belief.BeliefSets;
using Aplib.Core.Desire.Goals;
using Aplib.Core.Intent.Actions;
using Aplib.Core.Intent.Tactics;
using NUnit.Framework;
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;
using Aplib.Core.Desire.GoalStructures;
using Aplib.Core.Desire.DesireSets;
using Aplib.Core.Agents;
using Aplib.Integrations.Unity;

namespace Tests.AplibTests
{
    public class MyFirstAplibTest
    {
        /// <summary>
        /// A UnityTest behaves like a coroutine in Play Mode. In Edit Mode you can use `yield return null;` to skip a frame.
        /// </summary>
        [UnityTest]
        public IEnumerator PerformMyFirstAplibTest()
        {
            // Arrange
            // Create a belief set for the agent.
            MyFirstBeliefSet beliefSet = new();

            // Create an intent for the agent that moves the agent towards the target position.
            Action<MyFirstBeliefSet> moveTowardsTargetAction = new(
                beliefSet =>
                {
                    GameObject player = beliefSet.Player;
                    const float playerSpeed = 10f;
                    Vector3 playerPosition = player.transform.position;
                    Vector3 targetPosition = beliefSet.TargetPosition;
                    player.transform.position = Vector3.MoveTowards(playerPosition,
                        targetPosition,
                        maxDistanceDelta: playerSpeed * Time.deltaTime
                    );
                }
            );
            PrimitiveTactic<MyFirstBeliefSet> moveTowardsTargetTactic = new(moveTowardsTargetAction);

            // Create a desire for the agent to reach the target position.
            Goal<MyFirstBeliefSet> reachTargetGoal = new(
                moveTowardsTargetTactic,
                beliefSet =>
                {
                    GameObject player = beliefSet.Player;
                    Vector3 playerPosition = player.transform.position;
                    Vector3 targetPosition = beliefSet.TargetPosition;
                    return Vector3.Distance(playerPosition, targetPosition) < 0.1f;
                }
            );
            PrimitiveGoalStructure<MyFirstBeliefSet> reachTargetGoalStructure = new(reachTargetGoal);
            RepeatGoalStructure<MyFirstBeliefSet> repeat = new(reachTargetGoalStructure);
            DesireSet<MyFirstBeliefSet> desireSet = new(repeat);

            // Setup the agent with the belief set and desire set and initialize the test runner.
            BdiAgent<MyFirstBeliefSet> agent = new(beliefSet, desireSet);
            AplibRunner testRunner = new(agent);

            // Act
            yield return testRunner.Test();

            // Assert
            Assert.AreEqual(CompletionStatus.Success, agent.Status);
        }
    }
}

```

You now defined your first test! However, the BeliefSet of this test is still missing. To bridge the gap between aplib and your Unity scene, add its BeliefSet above your test class:

```csharp
public class MyFirstBeliefSet : BeliefSet
{
    /// <summary>
    /// The player object in the scene.
    /// </summary>
    public readonly Belief<GameObject, GameObject> Player = new(reference: GameObject.Find("Player"), x => x);

    /// <summary>
    /// The target position that the player needs to move towards.
    /// </summary>
    public readonly Belief<Transform, Vector3> TargetPosition =
        new(GameObject.Find("Target").transform, x => x.position);
}

```

Lastly, to prepare this test, add this final piece of code within your test class:

```csharp
[SetUp]
public void SetUp()
{
    Debug.Log("Starting test MyFirstAplibTest");
    SceneManager.LoadScene("FirstTestScene");
}

```

And you are done! You can now run the test in the test runner window you opened earlier, and it should succeed. If it does not succeed, make sure you have not forgotten the BeliefSet and SetUp, and also make sure you added the scene to the build settings!

## What you just did

To read upon what you just did, please read the [Quickstart Guide - Follow-up](https://github.com/team-zomsa/aplib.net/wiki/Quick-Start-Guide-%E2%80%90-Follow%E2%80%90Up).

# A sample project

Aplib is twofold: the project itself, and a Unity demo game. The demo serves as an example on how to implement aplib in your Unity game. The demo can be found in our [aplib.net-demo](https://github.com/team-zomsa/aplib.net-demo) repository. It also provides an implementation of the framework into Unity. You can use this game to test the functionality of the agent, or use it as a practice environment to write and run your own aplib tests.

If you would like to delve deeper into the demo game, please refer to the [Quickstart Guide - Follow-up](https://github.com/team-zomsa/aplib.net/wiki/Quick-Start-Guide-%E2%80%90-Follow%E2%80%90Up) and the demo repository.