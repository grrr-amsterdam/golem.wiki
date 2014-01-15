# Quickstart: Starting a new project

1. [Create a new project](project-build) or checkout an existing one.

1. Check het project uit met Golem
golem checkout projectNaam

2. Maak een database aan in Navicat of vergelijkbare db manager
Noem de database projectnaam_dev

3. Zorg ervoor dat de garp db user toegang heeft tot de database
User: garp_development
Pass: welovegarp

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