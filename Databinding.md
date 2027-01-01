<template>
    <lightning-card title="Data Binding Example">
        <div class="slds-p-around_medium">

            <lightning-input
                label="Enter Your Name"
                value={name}
                onchange={handleChange}>
            </lightning-input>

            <p>Hello, {name}!</p>

        </div>
    </lightning-card>
</template>
import { LightningElement } from 'lwc';

export default class DataBindingDemo extends LightningElement {

    name = 'Mounika';

    handleChange(event) {
        this.name = event.target.value;
    }
}
5. Understand each line
Code	Explanation
name = 'Mounika'	Declaring a property with a default value.
value={name}	Displays the property in the input field.
onchange={handleChange}	Calls the method when the input changes.
event	Contains information about the event.
event.target	Refers to the input component.
event.target.value	Gets the entered value.
this.name	Refers to the current component's name property.
<img width="782" height="669" alt="image" src="https://github.com/user-attachments/assets/b31a0232-36d8-4559-888c-89bc4669b850" />
<img width="678" height="170" alt="image" src="https://github.com/user-attachments/assets/9d3ee03e-da41-4026-b470-3e2ff2b4181b" />
9. Interview questions
Q: Does LWC support two-way data binding?

No. LWC supports one-way data binding. To update JavaScript properties from HTML, we use event handlers.

Q: Do we need @track for a string property?

No. Primitive properties such as strings, numbers and booleans are reactive by default when reassigned.

Q: What is reactivity?

When a property used in the template changes, LWC automatically updates the relevant UI.
<img width="613" height="387" alt="image" src="https://github.com/user-attachments/assets/facdb370-b208-4ef4-a6c7-2032d3d46e2e" />
<template>
    <lightning-card title="Employee Form">
        <div class="slds-p-around-medium">

            <lightning-input
                label="Employee Name"
                value={name}
                onchange={handleName}>
            </lightning-input>

            <lightning-input
                label="Designation"
                value={designation}
                onchange={handleDesignation}>
            </lightning-input>

            <lightning-input
                label="Location"
                value={location}
                onchange={handleLocation}>
            </lightning-input>

        </div>

        <div class="slds-p-around-medium">
            <h2><b>Employee Details</b></h2>
            <p>Name: {name}</p>
            <p>Designation: {designation}</p>
            <p>Location: {location}</p>
        </div>

    </lightning-card>
</template>
import { LightningElement } from 'lwc';

export default class EmployeeForm extends LightningElement {

    name = 'Mounika';
    designation = 'Salesforce Developer';
    location = 'Tirupathi';

    handleName(event) {
        this.name = event.target.value;
    }

    handleDesignation(event) {
        this.designation = event.target.value;
    }

    handleLocation(event) {
        this.location = event.target.value;
    }
}

