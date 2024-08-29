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
        <td>Search</td>
    </tr>
    <tr>
        <th>Actor</th>
        <td colspan="3">Investor</td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan="3">Investors search for a specific business.</td>
    </tr>
    <tr>
        <th rowspan="2">Basic Flow</th>
        <th>Actor</th>
        <th colspan="2">System</th>
    </tr>
    <tr>
        <td>
            1. The investor clicks the search criteria box and selects the title.<br>
            2. The investor clicks the search box and types the name of the business.<br>
            3. The investor clicks the submit button.
        </td>
        <td colspan="2">
            4. The system finds the business name using the investor's key.<br>
            5. The system sends all the businesses that match the name to the main page.
        </td>
    </tr>
    <tr>
        <th>Alternative Scenario</th>
        <td colspan="3">Investors search for a business that does not exist or is not yet published.</td>
    </tr>
    <tr>
        <th rowspan="2">Alternative Flow</th>
        <th>Actor</th>
        <th colspan="2">System</th>
    </tr>
    <tr>
        <td>
            1. The investor clicks the search criteria box and selects the title.<br>
            2. The investor clicks the search box and types the name of the business.<br>
            3. The investor clicks the submit button.
        </td>
        <td colspan="2">
            4. The system finds the business name by the investor's key but finds nothing.<br>
            5. The system sends a message to tell the investor that there is no business available.
        </td>
    </tr>
</table>

---

## Fully Dressed Use Cases

<table>
    <tr>
        <th>Use case ID</th>
        <td>ACT05</td>
        <th>Use case Name</th>
        <td>Create Business</td>
    </tr>
    <tr>
        <th>Primary Actor</th>
        <td colspan="3">Business Owner</td>
    </tr>
    <tr>
        <th>Stakeholder and interests</th>
        <td colspan="3">Business Owner, Administrator</td>
    </tr>
    <tr>
        <th>Preconditions</th>
        <td colspan="3">Business Owner must Log-In.</td>
    </tr>
    <tr>
        <th>Postconditions</th>
        <td colspan="3">Business should be created and saved in the database, pending admin approval.</td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan="3">A Business Owner creates a business, which must be approved by an admin.</td>
    </tr>
    <tr>
        <th rowspan="2">Basic Flow</th>
        <th>Actor</th>
        <th colspan="2">System</th>
    </tr>
    <tr>
        <td>
            1. They click the Create New Business button.<br>
            2. They fill in the business details, including a picture and selecting tags.<br>
            3. They click the create button.
        </td>
        <td colspan="2">
            1.1 The system sends them to create a business page.<br>
            1.2 The system shows the information fields that they need to fill.<br>
            3.1 The system saves the business into the database.<br>
            3.2 The system notifies the admin for approval.<br>
            3.3 The admin reviews and approves the business.<br>
            3.4 The system makes the business live and sends a confirmation message to the Business Owner.
        </td>
    </tr>
    <tr>
        <th>Alternative Scenario</th>
        <td colspan="3">A Business Owner creates a business but forgets to fill in some important information.</td>
    </tr>
    <tr>
        <th rowspan="2">Alternative Flow</th>
        <th>Actor</th>
        <th colspan="2">System</th>
    </tr>
    <tr>
        <td>
            1. They click the Create New Business button.<br>
            2. They fill in the business details, including a picture and selecting tags, but forget to put the owner of the business.<br>
            3. They click the create button.<br>
            4. They go back and fill in the owner field.<br>
            5. They click the create button again.
        </td>
        <td colspan="2">
            1.1 The system sends them to create a business page.<br>
            1.2 The system shows the information fields that they need to fill.<br>
            3.1 The system denies the creation and sends a message to inform them to fill in the field.<br>
            5.1 The system saves the business into the database, pending admin approval.<br>
            5.2 The admin reviews and approves the business.<br>
            5.3 The system makes the business live and sends a confirmation message to the Business Owner.
        </td>
    </tr>
</table>




