# HelpDesk

Microsoft Power Apps ticketing app for tracking hardware and software support issues inside an organization.

## Features

- Create tickets with title, category, priority, and description.
- Standard users can edit and delete their own tickets; admins can update status, assign tickets by email, and delete any ticket.
- Updates appear on both user and admin home screens.
- Power Automate sends email notifications when a ticket is created or changes status.

## Tech stack

- Microsoft Power Platform (Power Apps Canvas App: `Help Desk.msapp`)
- SharePoint (ticket storage)
- Power Automate (email notifications)

## Setup

Import `Help Desk.msapp` into Power Apps Studio and connect it to your SharePoint ticket list and Power Automate notification flow.

## Screenshots

<table>
  <tr>
    <td align="center"><b>Onboarding of users and admin</b><br><img src="https://user-images.githubusercontent.com/95186825/227797891-2c7b288f-9a94-43a8-8188-2ab21c66f5b8.jpg" width="250"/></td>
    <td align="center"><b>Users home screen</b><br><img src="https://user-images.githubusercontent.com/95186825/227797897-183c7a28-0c7d-4567-9e64-02268cc3f9c9.jpg" width="250"/></td>
    <td align="center"><b>Create tickets</b><br><img src="https://user-images.githubusercontent.com/95186825/227797902-1c820be5-2a10-4800-b0dc-78505356a65a.jpg" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><b>Ticket created</b><br><img src="https://user-images.githubusercontent.com/95186825/227797911-70fd7b3c-17f9-4df3-a9d0-b1c091ddfefe.jpg" width="250"/></td>
    <td align="center"><b>Admin home screen</b><br><img src="https://user-images.githubusercontent.com/95186825/227797924-6694fe7c-1a40-4249-82e8-1359b77b289d.jpg" width="250"/></td>
    <td align="center"><b>Edit ticket by admin</b><br><img src="https://user-images.githubusercontent.com/95186825/227797925-015a07e9-33c7-4c01-9699-5615cf96b3e9.jpg" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><b>Edited ticket on admin's home screen</b><br><img src="https://user-images.githubusercontent.com/95186825/227797930-361733fd-c73e-4a3f-b138-1360a13915e2.jpg" width="250"/></td>
    <td align="center"><b>Edited ticket on user's home screen</b><br><img src="https://user-images.githubusercontent.com/95186825/227797933-22e81e6b-28e3-4822-aec0-0a2f0f6ab5da.jpg" width="250"/></td>
    <td align="center"><b>Ticket Database</b><br><img src="https://user-images.githubusercontent.com/95186825/228584307-a6645995-1b7b-4f75-b92b-01a9c255ab8d.png" width="250"/></td>
  </tr>
</table>
