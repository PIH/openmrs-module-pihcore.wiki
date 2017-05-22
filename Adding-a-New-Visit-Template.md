

### Add New Encounter Type

Although called a "Visit Template", such a template is actually modelling behind the scenes using an encounter.  A Visit Template consists of multiple small forms, but behind the scenes the data is stored within a single encounter (with a few exceptions).

So when adding a Visit Template, the first thing to do is to [add a new Encounter Type as described here](Adding-a-New-Encounter-Type).

### Add Forms For New Sections

We need to add and new forms that we wish to include as sections within the Visit Template.  These new forms need to go in the  [htmlforms  folder](https://github.com/PIH/openmrs-module-pihcore/tree/master/omod/src/main/webapp/resources/htmlforms) in the PIH Core module.  Generally, visit templates are specific to country, so you should put your new forms in the country-specific subdirectory.

Note that by convention, section forms are named **section-[form_name].xml**.  Look in the haiti subdirectory off the htmlforms directory for examples.

Next, we need to create form for editing the basic encounter info: date, provider, and location, for this new Visit Template.  Generally you can just copy an existing basic form for an existing Visit Template (for and example [see this form](https://github.com/PIH/openmrs-module-pihcore/blob/master/omod/src/main/webapp/resources/htmlforms/haiti/primary-care-adult-followup.xml)), modifying the formUuid, formEncounterType, and formName attributes [in the htmlform tag](https://github.com/PIH/openmrs-module-pihcore/blob/master/omod/src/main/webapp/resources/htmlforms/haiti/primary-care-adult-followup.xml#L2) as well as the [header text](https://github.com/PIH/openmrs-module-pihcore/blob/master/omod/src/main/webapp/resources/htmlforms/haiti/primary-care-adult-followup.xml#L98).