# Quickstart: Starting a new project

1. [Create a new project](project-build) or [checkout an existing one](project-checkout).

2. Create a UTF-8 MySQL database and call it project name + "_d". The name has to match the setting in **/application/configs/db.ini** under *development*:
```
resources.db.params.dbname = my_project_name_d
```

3. Make sure the Garp database user has access.

  - User: **garp_development**
  - Pass: **welovegarp**

4. Voor overige db credentials in
Mochten er al gegevens zijn voor een production of staging omgeving, voer deze dan in onder:
application/configs/db.ini

5. Stel CDN in
Om afbeeldingen te renderen in view dient de CDN goed ingesteld te zijn. Informeer bij David of er voor het project een S3 server is. Zo niet gebruik dan de lokale url (bijv. loc.projectnaam.nl)

6. Routes

7. Controller actions

8. Views

9. Snippets creeëren
snippets.ini

10. Spawner
Zie ook de Spawner manual
11. Image scaling templates
$this->image()->render($datatype->image_id, ‘render_template);