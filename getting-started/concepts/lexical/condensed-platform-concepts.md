# Condensed platform concepts

## CAX Platform : Features and Functions

Commanders Act: cookie less platform for first-party customer data collection, normalization, enrichment, and real-time transmission.

### Components:

* Source: Libraries/APIs collect user actions (events) from various platforms (websites, apps, POS).
* Event: User actions tracked from sources and sent to CAX.
* Destination: Tools/partners receiving the collected data in suitable format. Examples include GA4, Facebook CAPI, Google Enhanced Conversion.
* Data store: Commanders Act's Big Data database for storing events and imported data. Enables event or user enrichment, user segmentation, and data analysis.
* Identity resolution
* Data Insights : Campaign analysis, Automatic Ads budget optimisation, Customer analytics, Control group

### Data Integration:

* Real-time tracking: Via One Tag, Javascript SDK, Google Tag Manager, Mobile SDKs, Rest API.
* Third-party tools: Destinations catalog, destination builder, webhook.
* Imports: Regular automated file imports (csv) corresponding to users, offline conversions, product catalogs, customs storage.
* Data API: Specific data transmission via Data JSON APIs.

### Data Quality:

* Trust: In-app reporting and daily email digests for for invalid events and in case errors occur on destinations.
* Event Specification UI: User interface dedicated to the definition of data schemas and the creation of validation rules.
* QA automation: Event specification for QA process automation and real-time alert definition.
* Data Cleansing UI : Live data transformation feature to fix errors on the raw data.
* Event Delivery UI: Quality check of outgoing data and event delivery over time report.
* Event Inspector UI: Source and destination inspectors for specific event analysis/QA/debug

## OneTag

1. Add a OneTag from the tag library of web containers. Options: Builder (no code) and Custom (manual code).
2.  Setup tag. Use `cact('trigger')` to record user actions. Format: `cact('trigger', '<event_name>', {<event_data>}, [config], [callback]);`. Events have names, properties. Example:

    ```
    cact('trigger','sign_up', {
      method: 'email', 
      user: {
          consent_categories: [1,3,4,6]
      }
    });
    ```
3. Event types: standard (recommended, predefined names, parameters) and custom (user-defined). You can use standard properties in custom events but also custom properties in standard events if you would like to.
4. User consent automatically included in all events in case of use of the Commanders Act CMP. With other CMP, manually add `consent_categories` inside `user`.
5. Override default parameters (`collectionDomain`, `sourceKey`, `siteId`) if needed. These parameters can be set on a global scope, to be applied to all events through the use of `cact('config')`.
6. Check your setup with the Event Inspector.
7. Create your first destination. Add it into the Commanders Act platform, configure it, attach a source to it, take care of the user consent, save, check the outgoing data.
8. Server-side consent management: an event is used by a destination only if the categories listed in the consent\_categories property match with those specified in the consent category field of the destination.
