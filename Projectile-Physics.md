The projectile system relies on an custom physics solution because they are GameObjects (yeah might change this to just traces)

```C#
  private void FixedUpdate()
  {

      if (Physics.SphereCast(lastPosition, projectileSize, transform.forward * 4, out hitInfo, 1f, mask))
      {

          if (hitInfo.collider.gameObject != owner)
          {

              if (hitInfo.collider.gameObject.GetComponent<DamageSystem>())

                  if (!explosive)
                  {
                      hitInfo.collider.gameObject.GetComponent<DamageSystem>().ReceiveDamage(damage, DamageSystem.DamageType.ballistic);
                  }

                  else
                  {
                      Collider[] hitColliders = Physics.OverlapSphere(this.transform.position, explosionradius);
                      foreach (var hitCollider in hitColliders)
                      {
                          if (hitCollider.gameObject.GetComponent<NPCAIBRAIN>() != null)
                          {
                              hitCollider.gameObject.GetComponent<DamageSystem>().ReceiveDamage(damage, DamageSystem.DamageType.ballistic);

                          }

                          else
                          {
                              if (hitCollider.gameObject.GetComponent<ShieldSystem>() != null)
                              {
                                  hitCollider.gameObject.GetComponent<ShieldSystem>().HitShield(damage, transform.position);
                                  hitshield = true;
                              }
                          }
                      }

                  }

              else
              {
                  if (hitInfo.collider.gameObject.GetComponent<ShieldSystem>() != null)
                  {
                      hitInfo.collider.gameObject.GetComponent<ShieldSystem>().HitShield(damage, transform.position);
                      hitshield = true;
                  }
              }
          }


          DestroyPRJ();

      }


      lastPosition = transform.position;
      StartCoroutine(RunPhysics());

  }

```
Then we run the physics calculation

```C#
    private IEnumerator RunPhysics()
    {
        velocity = ((transform.position - previousVelocity).magnitude) / Time.deltaTime;
        previousVelocity = transform.position;
        transform.position = previousVelocity + transform.forward  * Time.deltaTime * weaponVelocity;
       
        yield return null;
    } 

```

