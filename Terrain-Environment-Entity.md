This system handles the spawning of little stuff like rocks and grass. The way it works is by pre-calculating the position and orientation ONCE on load so after that all the engine has to do is spawn and destroy based on distance from the main camera.

```#C
    private void Start()
    {

        Invoke("GetCamera", 1); //We wait for the players camera to get registered 
        renderDistance = GetComponent<BoxCollider>().size.magnitude * 2;
        locationRadius = GetComponent<BoxCollider>().size;
        CalculateTranslations();

    }
```

First we grab the camera that the player is using which for this project is the only one active besides the skybox and TV cameras.

```#C
    void CalculateTranslations()
    {
        for (int i = 0; i < maxEntitiesInVolume; i++)
        {

            Vector3 pos = Vector3.zero;
            Quaternion rot = Quaternion.identity;
            float x = locationRadius.x;
            float z = locationRadius.z;




            RaycastHit hit;

            pos = transform.position + new Vector3(Random.Range(-x, x), 0, Random.Range(-z, z));
            if (Physics.Linecast(pos, new Vector3(pos.x, -100, pos.z), out hit))
            {
                pos.y = hit.point.y; //So we can spawn on uneven surfaces
            }


            rot = Quaternion.Euler(Random.Range(-180, 180), Random.Range(-180, 180), Random.Range(-180, 180));

            positions.Add(pos);
            rotations.Add(rot);



        }


    }
```

This is ran first and randomly generates the position and orientation of each entity which is then saved in the 'positions' and 'rotations' list which will be used from now on when instantiating new entities.
```#C
    void SpawnEntitys()
    {
        for (int i = 0; i < maxEntitiesInVolume; i++)
        {

            int x = Random.Range(0, terrainEnitity.Count());
            if (instancedEntities.Count > -1)
            {
                foreach (Vector3 obj in positions)
                {
                    if (positions[i] != obj)
                    {
                        instancedEntities.Add(Instantiate(terrainEnitity[x], positions[i], rotations[i]));
                        break;
                    }
                }
            }


        }


    }
```
The terrain entity system supports multiple variations within the same component so designers don't have to plop down multiple entity volumes to get a good mash of different objects.

'if (positions[i] != obj)' checks to make sure an entity is not in the same location so stuff doesn't get spawned inside each-other (most of the time). We use 'instancedEntities.Add()' so we can keep track of the entity for deletion when its far enough away from the camera. 'positions[i]' and 'rotations[i]' are the results of 'CalculateTranslations()' that runs once, so we don't have to keep summoning the 'Random.Range' and 'Physics.LineTrace' every time we spawn an entity which is very laggy when you have thousands of things stacked up to spawn.

[tee.webm](https://github.com/user-attachments/assets/a34b87d7-caad-488f-8e74-838ea0485c4a)
