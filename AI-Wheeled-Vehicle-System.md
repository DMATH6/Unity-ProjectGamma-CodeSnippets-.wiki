Decided on using Unitys navmesh system with as little modification as possible for wheeled vehicles. Right now this code has the AI behave like late 90's vehicles from shooters in terms of physics but for the moment part it suffices.

```C#
if (NPCAIBRAIN.targetGameObject)
{
    
    if(!NPCAIBRAIN.navMeshAgent.hasPath)
    {
        //UnityEngine.Random.Range is static for the moment
        NPCAIBRAIN.navMeshAgent.destination = NPCAIBRAIN.targetGameObject.transform.position + new Vector3(UnityEngine.Random.Range(-100, 100), 0, UnityEngine.Random.Range(-100, 100));
  
    }

    if(NPCAIBRAIN.navMeshAgent.speed > 5) //static for now, both > 5 and <= 2
    {
        float time = Time.deltaTime;

        //This code controls acceleration and deceleration for ai agents
        if (NPCAIBRAIN.navMeshAgent.remainingDistance <= 2 * NPCAIBRAIN.navMeshAgent.velocity.sqrMagnitude / NPCAIBRAIN.navMeshAgent.acceleration)
        {
            NPCAIBRAIN.navMeshAgent.angularSpeed -= NPCAIBRAIN.navMeshAgent.acceleration * time;
            NPCAIBRAIN.navMeshAgent.speed -= NPCAIBRAIN.navMeshAgent.acceleration * time;
        }
        else
        {
            NPCAIBRAIN.navMeshAgent.angularSpeed += NPCAIBRAIN.navMeshAgent.acceleration * time;
            NPCAIBRAIN.navMeshAgent.speed += NPCAIBRAIN.navMeshAgent.acceleration * time;
        }

    
    }
    else
    {
        NPCAIBRAIN.navMeshAgent.angularSpeed += maxVehicleSpeed;
        NPCAIBRAIN.navMeshAgent.speed += maxVehicleSpeed;
    }
    if(!NPCAIBRAIN.navMeshAgent.updateRotation) // Yeah why Unity was updateRotation not exposed in the inspector? Wasted hours on making an inferior version :(
    {
        NPCAIBRAIN.navMeshAgent.updateRotation = true; 
    }
  
}
```

Importantly this code only runs when an NPCAIBRAIN.targetGameObject is valid because in the future their will be other behaviors for vehicles. When it runs it sets a NPCAIBRAIN.navMeshAgent.destination with a random offset so the player and other enemy ai are not immediately ran over. The rest of the code is based around acceleration and deceleration to try and make the steering look more realistic. 

Yes with this current code their is a quirk where a vehicle with appear to 'slide' during certain environmental conditions due to 'NPCAIBRAIN.navMeshAgent.velocity.sqrMagnitude / NPCAIBRAIN.navMeshAgent.acceleration' until i find a better solution or a workaround.

[Video4.webm](https://github.com/user-attachments/assets/b106530e-cac4-4aed-bcd3-96acbacbaa55)
