Not too much code for this. We use a line trace

```C#
    if (!onStickeyPad && rigidBody.velocity.magnitude > 0.001f)
    {
        RaycastHit hit;
        if (Physics.Raycast(transform.position, -transform.up, out hit, 2))
        {
            var slopeRotation = Quaternion.FromToRotation(transform.up, hit.normal);
            transform.rotation = Quaternion.Slerp(transform.rotation, slopeRotation * transform.rotation, 2f * Time.fixedDeltaTime);
        }
        else { transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.identity, 2f * Time.fixedDeltaTime); }
    }
    else
    {
        if (onStickeyPad)
        {
            AlignToStickyPad();
        }

    }
```

We use hit.normal and 'FromToRotation()'. Stickypads require different code. This code uses a static lerp amount for now.

[Video3.webm](https://github.com/user-attachments/assets/bb496352-916b-4e1c-86b7-cfb5e60d7df2)
