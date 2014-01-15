# Quickstart: Starting a new project

## Code base
- [Create a new project](project-build) or [checkout an existing one](project-checkout).

## Database
- Create a UTF-8 MySQL database and call it project name + "_d". The name has to match the setting in **/application/configs/db.ini** under *development*:
```
resources.db.params.dbname = my_project_name_d
```
- Make sure the Garp database user has access.
```
User: garp_development
Pass: welovegarp
```
## Assets
- Prepare the CDN. Make sure your asset files are distributed to S3:
```
$ g cdn distribute --to=development
```

## Controller
Create some controller actions. If you're creating a new controller, make sure to add it to **/application/configs/acl.ini** as well. See [ACL](http://code.grrr.nl/garp3/wiki/acl) for more on that.

___________________________
```
Stuff below has to be cleaned up and translated!
--david
```

6. Routes

7. Controller actions

8. Views

9. Snippets creeëren
snippets.ini

10. Spawner
Zie ook de Spawner manual
11. Image scaling templates
$this->image()->render($datatype->image_id, ‘render_template);