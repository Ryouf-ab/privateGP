# Diyara (ديارا)

A personalized neighborhood and property recommendation website for Riyadh (IT 496 Graduation Project, King Saud University).

The whole website is in `diyara(2).zip`. It contains one folder, `diyara/`.

## Technology Used
- PHP 8
- MySql 5.7
- HTML
- CSS
- JavaScript
- Apache(MAMP)
- phpMyAdmin


## Requirements

- MAMP (tested with MAMP 5.0.7, PHP 8, MySQL 5.7). Apache runs on port 8888 and MySQL on port 8889, with user `root` and password `root`.
- If your MySQL uses another port, set the environment variable `DIYARA_DB_PORT` (see `db.php`).

## Setup

1. Unzip `diyara(2).zip` and copy the `diyara` folder into MAMP's `htdocs` folder.
2. Start MAMP and open phpMyAdmin.
3. Import these SQL files **in this order**:
   1. `diyara/data/diyara_schema.sql`: creates the `diyara_db` database and the `users`, `lifestyle_preferences` and `housing_preferences` tables.
   2. `diyara/data/diyara_data.sql`: creates and fills the `neighborhoods` (189) and `properties` (907) tables. Import it into `diyara_db`.
   3. `diyara/includes/sprint2_agent.sql`: links properties to real estate agents.
   4. `diyara/includes/sprint2_images.sql`: creates the `property_images` table for listing photos.
4. Open http://localhost:8888/diyara/index.php.

All four files are safe to import more than once.

## Using the website

- Register as a property seeker. Then save your Lifestyle Preferences (rate the six services from 0 to 5) and your Housing Preferences (budget, type, size, bedrooms).
- Neighborhood Recommendations ranks the 189 neighborhoods by the Neighborhood Service Suitability Score (`wsm.php`).
- Property Recommendations ranks the properties within your budget and type by the Property Match Score (`filter.php`).
- Register as a real estate agent to add, edit and delete your own listings with up to five photos each.

## Data

The data sources, the cleaning steps and the scripts are described in `diyara/data/README.md`.

## Troubleshooting

* Make sure Apache and MySQL are running in MAMP.
* Verify that Apache is using port 8888 and MySQL is using port 8889.
* Make sure all SQL files have been imported into the correct database (diyara_db).
* If MySQL is running on a different port, update the DIYARA_DB_PORT environment variable as described in db.php.
* If the website does not load, check the MAMP document root and ensure the diyara folder is located inside htdocs.


## Authors
• Amal alenazi 445201239
• Maria Alshamrani 445202990
• Ryoof alhuwaidi 443200970
• Leen almoqhim 445204203
