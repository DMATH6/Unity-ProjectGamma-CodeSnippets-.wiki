The ai management system is relatively simple. theirs a script called 'AI Manager' that is spawned in a scene and every NPC registers on start to the ai manager like this

```C#
    public void RegisterWithManager()
    {
        GameObject temp = GameObject.FindGameObjectsWithTag("Manager")[0];//Only 1 manager per scene 
        temp.GetComponent<AIManager>().character.Add(gameObject);
        if(GetComponent<TargetableByPlayer>())
        {
            temp.GetComponent<AIManager>().targets.Add(gameObject); // for the target selection system that the player uses
        }
    }

And on an NPC's destruction they de-register from the manager

    public void DeRegisterRegisterWithManager()
    {
        
        GameObject temp = GameObject.FindGameObjectsWithTag("Manager")[0]; //Only 1 manager per scene
        temp.GetComponent<AIManager>().character.Remove(gameObject);
        if (GetComponent<TargetableByPlayer>())
        {
            temp.GetComponent<AIManager>().targets.Remove(gameObject); // for the target selection system that the player uses
        }
    }
```

This allows the AI manager to do all the calculations when it comes to target selection for every npc. The ai manager than using a nested loop compares every object in the character list to see if they are valid targets and than pushes the result to the npc so its ai can do all the fun stuff.

```C#
 void PushTargetData()
 {
     character = character.OrderBy(x => Random.value).ToList();
     foreach (GameObject obj in character)
     {
         if (obj)
         {
             foreach (GameObject obj2 in character)
             {
                 if (obj2 && obj.GetComponent<NPCAIBRAIN>() && !obj.GetComponent<NPCAIBRAIN>().isPlayer)
                 {
                     if (obj != obj2)
                     {
                         if (obj2.GetComponent<NPCAIBRAIN>() && !obj2.GetComponent<NPCAIBRAIN>().isPlayer)
                         {
                             if (obj.GetComponent<NPCAIBRAIN>().teamID != obj2.GetComponent<NPCAIBRAIN>().teamID)
                             {
                                 if (Vector3.Distance(obj.transform.position, obj2.transform.position) < obj.GetComponent<NPCAIBRAIN>().detectionDistance)
                                 {
                                     obj.GetComponent<NPCAIBRAIN>().targetGameObject = obj2;
                                 }
                             }
                             else
                             {
                                 if (Vector3.Distance(obj.transform.position, obj2.transform.position) < obj.GetComponent<NPCAIBRAIN>().detectionDistance)
                                 {
                                     if (collectedPlayerObjects[0].GetComponent<FMAASMain>().enableDisablePlayerPossession)
                                     {
                                         obj.GetComponent<NPCAIBRAIN>().targetGameObject = collectedPlayerObjects[0];
                                     }
                                 }
                                 else
                                 {
                                     obj.GetComponent<NPCAIBRAIN>().targetGameObject = null;
                                 }
                             }
                         }
                     }
                 }
                 else
                 {
                     if (obj.GetComponent<NPCAIBRAIN>() && obj.GetComponent<NPCAIBRAIN>().isPlayer && Vector3.Distance(obj.transform.position, collectedPlayerObjects[0].transform.position) < obj.GetComponent<NPCAIBRAIN>().detectionDistance)
                     {
                         if (collectedPlayerObjects[0].GetComponent<FMAASMain>().enableDisablePlayerPossession)
                         {
                             obj.GetComponent<NPCAIBRAIN>().targetGameObject = collectedPlayerObjects[0];
                         }
                     }
                 }
             }
         }
     }
 }
```
![AI Manager Result](https://youtu.be/05BLG37zGP8)

The code should be under AI titled AI Management System
