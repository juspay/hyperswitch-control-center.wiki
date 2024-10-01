## What is the Change?
* Introduction of users at the profile level
* Ability to view data under analytics and payment operations at a profile, merchant or organisation level

### Previous workflow
Previously, we only had the concepts of Organisation and Merchant in the dashboard
* A user that signed up would by default be assigned organisation admin role. This user could then invite other people from their team under the hierarchy of Merchant for different roles like merchant admin, merchant view etc.
* Analytics and payment operations sections always had only merchant specific data with the ability to switch merchants at the top right
<img width="742" alt="Screenshot 2024-10-01 at 2 33 59 PM" src="https://github.com/user-attachments/assets/43e2b8bb-cd98-4a35-8085-5dc8030cb9c0">

### New workflow
1. Ability to invite users on a profile level
<img width="1082" alt="Screenshot 2024-10-01 at 3 09 30 PM" src="https://github.com/user-attachments/assets/7f4e9e2e-85a0-491e-bf7a-bdfd7dc9722d">


2. Ability to view complete team (all users under you) or people who are part of a specific profile, merchant or organisation, inside the Settings -> Users section
<img width="1093" alt="Screenshot 2024-10-01 at 3 12 52 PM" src="https://github.com/user-attachments/assets/501ff9af-9636-4df8-a9c7-f588d5e61478">


3. Ability to view all roles or roles defined at organisation, merchant or profile level
<img width="1124" alt="Screenshot 2024-10-01 at 3 13 59 PM" src="https://github.com/user-attachments/assets/f2bf048e-ec22-4806-9099-589c61485097">


4. Ability to switch between merchants, organisations, and profiles. The creation of new merchants and profiles happens via the same dropdown
<img width="856" alt="Screenshot 2024-10-01 at 2 59 18 PM" src="https://github.com/user-attachments/assets/a958e094-618a-4c2f-8187-d2ea732338b5">

5. Ability to view analytics on an organisation, merchant or profile level
<img width="1101" alt="Screenshot 2024-10-01 at 3 27 37 PM" src="https://github.com/user-attachments/assets/a35af569-7501-4540-9246-bff890fd87d1">

6. Ability to view merchant or profile specific data in payment operations
<img width="1103" alt="Screenshot 2024-10-01 at 3 28 21 PM" src="https://github.com/user-attachments/assets/f51e8369-7923-4e43-85ec-87c2bf3ad5e3">

7. Connectors and workflows now by default take the profile id that is selected in the dashboard. Previously, profile selection was provided as a choice during the setup
<img width="1070" alt="Screenshot 2024-10-01 at 3 29 28 PM" src="https://github.com/user-attachments/assets/cd09c64e-5496-4c21-bffd-b678cfb7fbe1">

8. API keys were, and still are, available only at the merchant level

9. The Configure PMTs page now exclusively displays payment methods related to the specific profile selected in the current view.

10. Global search allows users to find payments based on their access level. Organisation level users can search across all merchants and profiles within their organisation, merchant-level users can search across all profiles within their merchant, and profile-level users are restricted to their own profile. If a user belongs to multiple merchants or profiles, the search will include results from all their associated accounts
<img width="757" alt="Screenshot 2024-10-01 at 4 28 13 PM" src="https://github.com/user-attachments/assets/516637c3-3a31-4db9-8694-1814771c2e9f">



### Things to note:
1. The dashboard pages adapt to the context of the currently selected profile, merchant, or organisation. To view data or invite users for a different profile, merchant, or organisation, simply switch the selection using the dropdown. Once the appropriate context is set, the pages will adjust accordingly, allowing you to proceed with the workflows as described above.

2. Merchant admins can access merchant and profile-level selections in the analytics, team, and payment operations pages. Org admins have access to organisation, merchant, and profile-level options, while profile admins are limited to profile-level options only.




