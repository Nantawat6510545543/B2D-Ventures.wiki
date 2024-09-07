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

<table>
    <tr>
        <th>Use case ID</th>
        <td>B2D_C02</td>
        <th>Use case Name</th>
        <td>Pledge Funds</td>
    </tr>
    <tr>
        <th>Actor</th>
        <td colspan="3">Investor</td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan="3">Investors pledge funds to a business they are interested in.</td>
    </tr>
    <tr>
        <th>Basic Flow</th>
        <td colspan="3">
            <ol>
                <li>Investors select the business they want to support.</li>
                <li>The system displays the funding options.</li>
                <li>Investors enter the amount they wish to pledge and confirm the transaction.</li>
                <li>The system processes the pledge and updates the funding progress of the business.</li>
            </ol>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Use case ID</th>
        <td>B2D_C03</td>
        <th>Use case Name</th>
        <td>Manage Investments</td>
    </tr>
    <tr>
        <th>Actor</th>
        <td colspan="3">Investor</td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan="3">Investors view and manage their active investments on the platform.</td>
    </tr>
    <tr>
        <th>Basic Flow</th>
        <td colspan="3">
            <ol>
                <li>Investors navigate to the "Manage Investments" section.</li>
                <li>The system displays a list of active investments.</li>
                <li>Investors select an investment to view details, update preferences, or withdraw funds.</li>
                <li>The system saves any changes and updates the investor’s account.</li>
            </ol>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Use case ID</th>
        <td>B2D_C04</td>
        <th>Use case Name</th>
        <td>Track Funding Progress</td>
    </tr>
    <tr>
        <th>Actor</th>
        <td colspan="3">Business Owner</td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan="3">Business owners track the progress of funding for their business.</td>
    </tr>
    <tr>
        <th>Basic Flow</th>
        <td colspan="3">
            <ol>
                <li>Business owners log into their account.</li>
                <li>The system displays the current funding status of their business.</li>
                <li>Business owners view detailed progress reports, including pledges received and remaining targets.</li>
                <li>The system provides insights and recommendations for achieving funding goals.</li>
            </ol>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Use case ID</th>
        <td>B2D_C05</td>
        <th>Use case Name</th>
        <td>Manage User Accounts</td>
    </tr>
    <tr>
        <th>Actor</th>
        <td colspan="3">Admin</td>
    </tr>
    <tr>
        <th>Description</th>
        <td colspan="3">Admin manages user accounts on the platform.</td>
    </tr>
    <tr>
        <th>Basic Flow</th>
        <td colspan="3">
            <ol>
                <li>Admin logs into the admin panel.</li>
                <li>The system displays a list of all user accounts.</li>
                <li>Admin selects a user account to view details, update information, or suspend the account.</li>
                <li>The system saves the changes and sends a notification to the affected user.</li>
            </ol>
        </td>
    </tr>
</table>

<table>
    <thead>
        <tr>
            <th>Use case ID</th>
            <th>Use case Name</th>
            <th>Actor</th>
            <th>Description</th>
            <th>Basic Flow</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>B2D_C06</td>
            <td>Create and Manage Investor Account</td>
            <td>Investor</td>
            <td>Investors create an account and manage their personal details to access the platform and ensure their account is accurate.</td>
            <td>
                1. Investor clicks on the "Sign Up" button and provides personal information.<br>
                2. The system verifies the details and creates an account.<br>
                3. Investor logs in securely with their credentials.<br>
                4. The system allows the investor to update personal details and preferences from their account dashboard.
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>Use case ID</th>
            <th>Use case Name</th>
            <th>Actor</th>
            <th>Description</th>
            <th>Basic Flow</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>B2D_C07</td>
            <td>Browse Investment Opportunities</td>
            <td>Investor</td>
            <td>Investors browse and search through available investment opportunities using various filters.</td>
            <td>
                1. Investor logs into the platform.<br>
                2. The system displays a list of available investment opportunities.<br>
                3. Investor applies filters (e.g., industry, location, funding stage) to narrow down the options.<br>
                4. Investor sorts the results based on their preferences (e.g., most funded, newest).
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>Use case ID</th>
            <th>Use case Name</th>
            <th>Actor</th>
            <th>Description</th>
            <th>Basic Flow</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>B2D_C08</td>
            <td>Pledge or Invest Funds</td>
            <td>Investor</td>
            <td>Investors pledge or invest funds in a startup while understanding any platform fees.</td>
            <td>
                1. Investor selects a startup to invest in.<br>
                2. The system displays the investment details, including a 3% fee.<br>
                3. Investor enters the amount to invest and confirms the transaction.<br>
                4. The system processes the investment and updates the investor’s portfolio and the startup’s funding progress.
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>Use case ID</th>
            <th>Use case Name</th>
            <th>Actor</th>
            <th>Description</th>
            <th>Basic Flow</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>B2D_C09</td>
            <td>Investor Notifications</td>
            <td>Investor</td>
            <td>Investors receive email and real-time platform notifications about investment opportunities, updates, and confirmations.</td>
            <td>
                1. The system sends email notifications about new opportunities, transaction confirmations, and updates.<br>
                2. Investor logs in to the platform and sees real-time notifications.<br>
                3. Investor clicks on the notifications to view detailed information or take action.
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>Use case ID</th>
            <th>Use case Name</th>
            <th>Actor</th>
            <th>Description</th>
            <th>Basic Flow</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>B2D_C10</td>
            <td>Investment Performance Dashboard</td>
            <td>Investor</td>
            <td>Investors access a dashboard to track their investments' performance and returns.</td>
            <td>
                1. Investor logs into the platform and navigates to their dashboard.<br>
                2. The system displays a summary of all active investments, including performance metrics and returns.<br>
                3. Investor clicks on individual investments to view detailed performance data.
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>Use case ID</th>
            <th>Use case Name</th>
            <th>Actor</th>
            <th>Description</th>
            <th>Basic Flow</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>B2D_C11</td>
            <td>Create and Manage Startup Account</td>
            <td>Startup Founder</td>
            <td>Startup founders securely create an account, log in, and manage their business profile.</td>
            <td>
                1. Startup founder clicks on "Sign Up" and provides company information.<br>
                2. The system verifies the details and creates an account.<br>
                3. Startup founder logs in securely and updates the company's profile and preferences.
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>Use case ID</th>
            <th>Use case Name</th>
            <th>Actor</th>
            <th>Description</th>
            <th>Basic Flow</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>B2D_C12</td>
            <td>Create Detailed Startup Page</td>
            <td>Startup Founder</td>
            <td>Startup founders create detailed pages for their business, including descriptions, financials, and multimedia content.</td>
            <td>
                1. Startup founder logs into the platform.<br>
                2. The system prompts the founder to create a detailed page.<br>
                3. Founder uploads descriptions, team information, financial details, and equity options.<br>
                4. The system allows the founder to upload images and videos for a more engaging presentation.
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>Use case ID</th>
            <th>Use case Name</th>
            <th>Actor</th>
            <th>Description</th>
            <th>Basic Flow</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>B2D_C13</td>
            <td>Track Fundraising Progress</td>
            <td>Startup Founder</td>
            <td>Startup founders track their fundraising progress via a dashboard that shows funds raised and investor details.</td>
            <td>
                1. Startup founder logs into their account and navigates to the fundraising dashboard.<br>
                2. The system displays the current amount of funds raised.<br>
                3. The dashboard includes detailed investor information and allows the founder to monitor individual contributions.
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>Use case ID</th>
            <th>Use case Name</th>
            <th>Actor</th>
            <th>Description</th>
            <th>Basic Flow</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>B2D_C14</td>
            <td>Startup Notifications</td>
            <td>Startup Founder</td>
            <td>Startup founders receive email and real-time notifications regarding investment activity.</td>
            <td>
                1. The system sends email notifications about new investments and other updates.<br>
                2. Startup founder logs into the platform and sees real-time notifications about new investor activity.<br>
                3. Founder clicks on the notifications to view investor details or respond to queries.
            </td>
        </tr>
    </tbody>
</table>

<table>
    <thead>
        <tr>
            <th>Use case ID</th>
            <th>Use case Name</th>
            <th>Actor</th>
            <th>Description</th>
            <th>Basic Flow</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>B2D_C15</td>
            <td>Engage with Investors via Discussion Feature</td>
            <td>Startup Founder</td>
            <td>Startup founders engage with investors through a discussion feature to build trust and answer questions.</td>
            <td>
                1. Investor initiates a discussion with the startup founder via the platform.<br>
                2. The system notifies the startup founder of the query.<br>
                3. The founder responds to the investor through the platform’s discussion interface.
            </td>
        </tr>
    </tbody>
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




