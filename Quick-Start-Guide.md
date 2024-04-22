# How to define your first aplib test

1. Within Unity, import [our NuGet package](https://www.nuget.org/packages/Aplib.Core) if you have not done so already. For more information on how to do so, please see the installation section in the [README in the Aplib.Net repository](https://github.com/team-zomsa/aplib.net).
2. In preparation of our test, add a `Player` and a `Target` object. What type of object does not matter, as long as both are named this exact way.
3. In your Unity project, right-click the Asset folder and select Create > Testing > Test Assembly Folder.
4. Then, open the Unity Test Runner window in Window > General, and open the play-mode tests. Click on the big button asking you to create a new assembly for the tests. Click this, and you should now be able to create new tests.
5. To create a new test, right-click on the tests folder you just created, and click on Create > Testing > Test-script. Now, this will import a test template. We will adjust this template.
6. Replace the contents of the file, with the following:

```csharp
using Aplib;
using Aplib.Core;
using Aplib.Core.Belief;
using Aplib.Core.Desire;
using Aplib.Core.Desire.Goals;
using Aplib.Core.Intent.Actions;
using Aplib.Core.Intent.Tactics;
using NUnit.Framework;
using System.Collections;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;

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

You now defined your first test! However, the BeliefSet of this test is still missing. To bridge the gap between aplib and your Unity scene, add its BeliefSet above your test:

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

Lastly, to prepare this test, add this final piece of code:

```csharp
[SetUp]
public void SetUp()
{
    Debug.Log("Starting test MyFirstAplibTest");
    SceneManager.LoadScene("FirstTestScene");
}
```

And you are done! You can now run the test in the test runner window you opened earlier, and it should succeed.

## What you just did

To read upon what you just did, please read the [Quickstart Guide - Follow-up](https://github.com/team-zomsa/aplib.net/wiki/Quick-Start-Guide-%E2%80%90-Follow%E2%80%90Up).

# A sample project

Aplib comes in two-fold: the project itself, and a Unity demo game. The demo acts as a sample on how to implement aplib in your Unity game. The demo can be found in our [aplib.net-demo](https://github.com/team-zomsa/aplib.net-demo) repository. It also provides an implementation of the framework into Unity. You can use this game to test the functionality of the agent, or use it as a practice environment to write and run your own aplib tests.

If you would like to delve into the demo game, please refer to the [Quickstart Guide - Follow-up](https://github.com/team-zomsa/aplib.net/wiki/Quick-Start-Guide-%E2%80%90-Follow%E2%80%90Up) and the demo repository.