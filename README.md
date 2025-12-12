# GCP MYSQL Schema Export & Import

📘 MySQL Schema Export & Import (Cloud SQL)

This repository contains documentation and files related to exporting a schema-only dump from a MySQL database using MySQL Workbench, and importing it into a Google Cloud SQL (MySQL) instance.

🧾 What This Does

Instead of exporting data, we export only the structure (tables, indexes, stored procedures, triggers, etc.) of a MySQL database — then import that structure into a Cloud SQL instance.

This is useful when you need to:

- Recreate database schema in a new environment

- Version control your database structure

- Migrate schema without data
