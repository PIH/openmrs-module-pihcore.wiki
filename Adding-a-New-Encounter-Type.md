
1. Add a new Encounter Type Descriptor [here](https://github.com/PIH/openmrs-module-pihcore/blob/master/api/src/main/java/org/openmrs/module/pihcore/metadata/core/EncounterTypes.java ).
(I use the following page to generate a random uuid: https://www.uuidgenerator.net/)

2. Then add that new descriptor to the [Encounter Type Bundle](https://github.com/PIH/openmrs-module-pihcore/blob/master/api/src/main/java/org/openmrs/module/pihcore/deploy/bundle/core/EncounterTypeBundle.java).

3. So we can reference the Encounter Type via UUID from within JavaScript, we should add the uuid to constants.js as done [here](https://github.com/PIH/openmrs-module-pihcore/blob/master/omod/src/main/webapp/resources/scripts/visit/constants.js#L358).

4. Also, add the Encounter Type to the messages.properties in the Mirebalais module in the format shown [here](https://github.com/PIH/openmrs-module-mirebalais/blob/master/api/src/main/resources/messages.properties#L247).

5. Translate via Transifex, and pull the new changes into the Mirebalais module (this can be done at a later date)

Note: If this is an encounter type that should be shared with other Haiti implementations (i.e. iSante), instead of steps 1 and 2 above, you could add the Encounter Type to HaitiEncounterTypes and the HaitiEncounterTypeBundle in the Haiti Core module. 