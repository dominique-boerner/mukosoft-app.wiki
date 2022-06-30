## General design

The app communicates via a NestJS back-end with a Contentful CMS, which contains all the recipes for the cookbook. For the autocompletion of medications, a local XML file containing medications is accessed.

![MukoSoft Architecture](https://raw.githubusercontent.com/mukosoft/mukosoft-app/main/.github/assets/wiki/mukosoft-architecture.jpg)

## Storing user data

User data is stored locally on the users' end devices. This includes:
* Medications
* Settings
* Vitaldata
* User specific data (name, birthdate,...)

The data itself is stored FHIR R4 compliant.


