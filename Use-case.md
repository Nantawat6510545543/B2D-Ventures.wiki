# Use case diagram

![Use case diagram (1)](https://github.com/user-attachments/assets/2a5cd119-7c7a-4fd0-a31c-afcf7ea7b260)

# Use Cases Overview

## Casual Use Cases

<table>
    <tr>
        <th>Use case ID</th>
        <td>B2D_C01</td>
        <th>Use case Name</th>
        <td>View Business Details</td>
    </tr>
    <tr>
        <th>Actor</th>
        <td colspan="3">Investor</td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan="3">Investor view the details of a business for useful information. </td>
    </tr>
    <tr>
        <th>Basic Flow</th>
        <td colspan="3">
            1.Investors click the View Details button on the business in which they are interested. <br>
            2.The system sends them to the detail page of that business. <br>
            3.The investors view the details.
        </td>
    </tr>
</table>

---

## Brief Use Cases

<table>
    <tr>
        <th>Use case ID</th>
        <td>B2D_B01</td>
        <th>Use case Name</th>
        <td>(use case Name)</td>
    </tr>
    <tr>
        <th>Actor</th>
        <td colspan="3"></td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan="3"></td>
    </tr>
    <tr>
        <th>Basic Flow</th>
        <td colspan="3"></td>
    </tr>
    <tr>
        <th>Alternative Scenario</th>
        <td colspan="3"></td>
    </tr>
    <tr>
        <th>Alternative Flow</th>
        <td colspan="3"></td>
    </tr>
</table>

---

## Fully Dressed Use Cases

<table>
    <tr>
        <th>Use case ID</th>
        <td>ACT05</td>
        <th>Use case Name</th>
        <td>Create Activity</td>
    </tr>
    <tr>
        <th>Primary Actor</th>
        <td colspan="3">Activity Organizer</td>
    </tr>
    <tr>
        <th>Stakeholder and interests</th>
        <td colspan="3">Customer, Administrator</td>
    </tr>
    <tr>
        <th>Preconditions</th>
        <td colspan="3">- Activity Organizer must Log-In.</td>
    </tr>
    <tr>
        <th>Postconditions</th>
        <td colspan="3">- Activity should be created and saved in the database.</td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan="3">An Activity Organizer creates an activity.</td>
    </tr>
    <tr>
        <th rowspan="2">Basic Flow</th>
        <th>Actor</th>
        <th colspan="2">System</th>
    </tr>
    <tr>
        <td>
            1. They click the Create New Activity button.<br>
            2. They fill the activity details including picture and select tags.<br>
            3. They click the create button.
        </td>
        <td colspan="2">
            1.1 The system sends them to create an activity page.<br>
            1.2 The system shows the information field that they need to fill.<br>
            3.1 The system saves the activity into the database.<br>
            3.2 The system sends them to the main page and sends a confirmation message.
        </td>
    </tr>
    <tr>
        <th>Alternative Scenario</th>
        <td colspan="3">An Activity Organizer creates an activity but forgets to fill in some important information.</td>
    </tr>
    <tr>
        <th rowspan="2">Alternative Flow</th>
        <th>Actor</th>
        <th colspan="2">System</th>
    </tr>
    <tr>
        <td>
            1. They click the Create New Activity button.<br>
            2. They fill the activity details including picture and select tags but forget to put the owner of the activity.<br>
            3. They click the create button.<br>
            4. They go back and fill in the owner field.<br>
            5. They click the create button.
        </td>
        <td colspan="2">
            1.1 The system sends them to create an activity page.<br>
            1.2 The system shows the information field that they need to fill.<br>
            3.1 The system denies the creation and sends a message to inform them to fill the field.<br>
            5.1 The system saves the activity into the database.<br>
            5.2 The system sends them to the main page and sends a confirmation message.
        </td>
    </tr>
</table>


