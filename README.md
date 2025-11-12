# Ex.No.10_-Miniproject-in-Unity

## Aim

To design and implement a Snake Game in Unity where the player controls a snake to collect food, increase its length, and avoid collisions.

## Software Requirements

Unity Hub & Unity Editor 

Visual Studio / VS Code (for scripting)

C# Programming Language

## Algorithm / Steps

1.Create Scene:

Open Unity and create a new 2D project.

Set up a background grid or play area using sprites.

2.Create the Snake Head:

Add a Sprite object and name it “SnakeHead”.

3.Attach a Rigidbody2D (set to Kinematic) and a BoxCollider2D.

Create Food Prefab:

Add another sprite for food (like a small square).

Attach a Collider2D and mark it as “Is Trigger”.

Make it a prefab named “FoodPrefab”.

4.Scripting the Snake:

Write a C# script for controlling snake movement, growth, and collision detection.

Add food spawning logic.

5.Game Logic:

When the snake eats food, a new segment is added.

If the snake collides with itself or the border, the game restarts or ends.

6.Add UI Elements:

Display score using UI → Text (TMP).

Add “Game Over” message with a Restart button.

7.Test and Debug:

Run the game in Play Mode.

Verify that movement, food collection, and game-over logic work smoothly.

## C# Script: SnakeController.cs
```
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class SnakeController : MonoBehaviour
{
    public float moveSpeed = 5f;
    public Transform segmentPrefab;
    public int initialSize = 3;

    private Vector2 direction = Vector2.right;
    private List<Transform> segments;

    void Start()
    {
        segments = new List<Transform>();
        segments.Add(this.transform);

        for (int i = 1; i < initialSize; i++)
        {
            Grow();
        }
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.W)) direction = Vector2.up;
        else if (Input.GetKeyDown(KeyCode.S)) direction = Vector2.down;
        else if (Input.GetKeyDown(KeyCode.A)) direction = Vector2.left;
        else if (Input.GetKeyDown(KeyCode.D)) direction = Vector2.right;
    }

    void FixedUpdate()
    {
        for (int i = segments.Count - 1; i > 0; i--)
        {
            segments[i].position = segments[i - 1].position;
        }

        this.transform.position = new Vector3(
            Mathf.Round(this.transform.position.x) + direction.x,
            Mathf.Round(this.transform.position.y) + direction.y,
            0.0f
        );
    }

    public void Grow()
    {
        Transform segment = Instantiate(segmentPrefab);
        segment.position = segments[segments.Count - 1].position;
        segments.Add(segment);
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.tag == "Food")
        {
            Grow();
            Destroy(other.gameObject);
        }
        else if (other.tag == "Wall" || other.tag == "Tail")
        {
            SceneManager.LoadScene(SceneManager.GetActiveScene().name);
        }
    }
}
```

C# Script: FoodSpawner.cs
```
using UnityEngine;

public class FoodSpawner : MonoBehaviour
{
    public GameObject foodPrefab;
    public BoxCollider2D gridArea;

    void Start()
    {
        SpawnFood();
    }

    public void SpawnFood()
    {
        Bounds bounds = gridArea.bounds;
        float x = Mathf.Round(Random.Range(bounds.min.x, bounds.max.x));
        float y = Mathf.Round(Random.Range(bounds.min.y, bounds.max.y));
        Instantiate(foodPrefab, new Vector3(x, y, 0.0f), Quaternion.identity);
    }
}

Inspector Setup

SnakeHead: Attach SnakeController script.

FoodSpawner: Attach FoodSpawner script and assign grid area.

Tags: Add tags Food, Wall, and Tail.

UI: Add a score text and Game Over panel.
```
## Output

![dc7a04d2-82cb-4483-856e-c8befb2a93de](https://github.com/user-attachments/assets/bd3b3896-4ea2-4a75-854f-cfbd6b79fa64)


Result

Successfully developed a Snake Game in Unity where the snake moves, grows on eating food, and restarts upon collision.
