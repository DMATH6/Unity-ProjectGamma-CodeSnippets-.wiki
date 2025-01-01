This system is fairly simple. On the moving platform side this sets the reference moving platform object in the biped and the rest is handled in the biped after that. 

```C#
    private void OnTriggerEnter(Collider other)
    {
        if (other.GetComponent<FMAASMain>())
        {
           
            target = other.gameObject;
            target.GetComponent<FMAASMain>().movingPlatform = gameObject;
            target.GetComponent<FMAASMain>().onMovingPlatform = true;
           
        }

    }
```



```C#
      if (onMovingPlatform)
      {              
          rigidBody.AddForce(rigidBody.velocity + movingPlatform.GetComponent<Rigidbody>().velocity * 2);                                             
          rigidBody.MovePosition(actor.transform.position + currentMovement * Time.fixedDeltaTime * 0.25f);
      }
```

So we first check if the biped OnMovingPlatform is true otherwise the normal movement system is used. If the biped is on a moving platform than we do a calculation that combines the velocity of the platform and biped. 

[Video2.webm](https://github.com/user-attachments/assets/27af03aa-236d-4851-b824-fe58db5d5ce1)
