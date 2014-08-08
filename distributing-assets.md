After you've built your CSS, JS and static images, you will have to distribute them if the designated environment is running S3. This is configured in **/application/configs/assets.ini**

## Distribute to a specific environment
```
$ g cdn distribute --to=staging
```
The *staging* parameter above could also be **development**, **production** or **integration**.
Be careful to specify the correct environment, otherwise you'll have to roll it back to prevent code vs code conflicts.

## Distributing specific assets or folders
If you want to distribute specific assets, you can add it to the command; the string will match all folders or files. 
```
$ g cdn distribute --to=staging block-bg.jpg
```
or:
```
$ g cdn distribute --to=staging block
```
Note: **block** will match **block-bg.jpg**, as well as folders called **block** (including their contents).

## Rolling back
Roll assets back by checking out the master branch (or the one running on the harmed server), building and distributing again to correct it.