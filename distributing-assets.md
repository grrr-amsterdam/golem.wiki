After you've built your CSS, JS and static images, you will have to distribute them if the designated environment is running S3. This is configured in **/application/configs/assets.ini**

## Distribute to a specific environment
```
$ g cdn distribute --to=staging
```
The *staging* parameter above could also be **production** or **integration**.
Be careful to specify the correct environment, otherwise you'll have to roll it back to prevent code vs code conflicts.

## Rolling back
Roll assets back by checking out the master branch (or the one running on the harmed server), building and distributing again to correct it.