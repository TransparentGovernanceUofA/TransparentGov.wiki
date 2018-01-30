Detailed user stories go here using the following template:

<table>
  <tr>
    <th>US.X</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a _______ I want to ______ so that I can ________.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>______</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP (Must be in product), Secondary (should have if possible), Tertiary (left for a future extension of project)</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed -> Accepted -> In Progress -> In Review -> Completed</td>
  </tr>
</table>

## Known Actors
The following people are expected to use the system
1. Citizen: Any member of the public, granted access to public records. They are not expected to be technically minded, nor to have any real knowledge of the types of data available to them.
2. Member: A member of any of the governing boards, produces the records, is expected to have intermediate technical ability and inherent knowledge of the types and topics of records available.
3. Admin: A user that administers and controls the backend of the system

## Requirements Types
1. Functional: requirements detailing a feature of the system that can be used to obtain a goal
2. Non-functional: requirements detailing a quality of the system that is experienced as it is used.


# MVP Requirements

These user stories outline the MVP (minimum viable product), or the product in a state that could be turned over to the client and used as is. Therefore these user stories are a functional subset of the final features of the product, and will be completed before work on Secondary or Tertiary user stories begins. These requirements are organized according to the following envisioned process: Data Ingestion, Data Analysis, Data Presentation

## Ingestion

<table>
  <tr>
    <th>US.23</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As an Admin I want to be able to provide an updated dump of data from our Sharepoint system (that matches the same schema as the original dump), and have the system automatically update its information, so that I can avoid manually updating the system.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.24</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As an Admin I want to be able to provide a set of new PDFs, and have the system automatically scrape new text and update its information, so that I can avoid manually updating the system.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.25</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As an Admin I want to be able to provide a set of new PDFs, and have the system automatically scrape new text and update its information, so that I can avoid manually updating the system.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

## Analysis

<table>
  <tr>
    <th>US.26</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As an Admin I want to have the system automatically detect new entities from structured data so that I can easily update the system's knowledge.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.27</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As an Admin I want to have the system automatically detect new information about entities from unstructured (or scraped) data so that I can easily update the system's knowledge.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.28</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As an Admin I want to have the system automatically detect new and previously known topics from any text it is fed so that they can be later analyzed or organized.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.29</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As an Admin I want to have the system automatically detect link topics or entities to any text that mentions them, so that they can be later recalled.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>


## Presentation
<table>
  <tr>
    <th>US.17</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Member I want to be able to perform a basic search (containing only 1 key phrase) in less than 5 seconds so that I can find PDFs I need before a meeting begins.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.18</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want to perform an advanced search (containing several key phrases) in less than 10 seconds so that I can get PDFs that match a very specific set of criteria.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.19</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want to have complete documentation of the search functionalities or query language so that I can learn what I can do to have better searches.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.21</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want to be guided through a complex search so that I can learn to use the more advanced features of the search</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.22</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen I want to see a short visualization of mention frequency when I perform a search so that I can understand when a topic has gone stale or if it is currently highly mentioned.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.5</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want to view the key information about a searched entity so that I can learn about one quickly without making a lot of searches.
<br>(eg1. Member - Name, Role, Term Start, Term End, Status, Email Address, Faculty, Job Title, committees sits on etc. 
  eg2: Committee - Name, Committee ID, Description, Committee Coordinators Names Etc.)</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.20</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want to be able to access the system from a mobile device presented in a mobile-friendly format so that it is more user-friendly.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.2</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Member I want to be able to search the full text of all PDFs so that I can find topics that are mentioned anywhere in a document.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.6</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As an Admin I want to be able to edit or remove PDFs so that I can control what information is accessible to the public.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.8</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want to be able see which committees a member sits on.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>


<table>
  <tr>
    <th>US.9</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want to be able to make a search from the front page so that I can quickly find PDFs without having to navigate menus.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>


<table>
  <tr>
    <th>US.10</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want to be able to see synonyms and related topics to my search term. 
(eg1. ethics - moral, justice, human rights; 
eg2: Adam - Did you mean Adam Brown or Adam Smith?)</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>


<table>
  <tr>
    <th>US.11</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want my misspelled search term to be corrected so that I can find the correct topics from any document.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>MVP</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>







# Secondary User Stories

These user stories describe features that extend or compliment those that will be found in the MVP. The goal is to either have the ground laid to implement these features in a future development, or to have them almost or completely developed by the end of the project. But they will not be implemented until the MVP is viable.









<table>
  <tr>
    <th>US.12</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want to compensate for common input typing errors so that I can find the correct topics from any document. 
(eg: plant - did you mean planet)</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>Secondary</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.13</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen or Member I want to be able to see results that are related to the root word/derivative words of my search term so that I can find the exact topic anywhere in a document.
(eg. ethics, ethical, ethically)</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen, Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>Secondary</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.1</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen I want to be presented with a list of predefined searches so that I can answer questions without knowing what is available to me yet.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>Secondary</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>












# Tertiary User Stories

These user stories describe features of the system that may be useful to keep in mind, but will not be implemented by the team at this time. This is useful for keeping track of which parts of the system need to be made extensible for future development.













<table>
  <tr>
    <th>US.14</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Member I want to be able to get a list of PDFs that will be relevant to my meetings today so that I can quickly get up to speed for a meeting.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Member</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>Tertiary</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.15</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen I want to be able to tell the governance boards what sort of information I am looking for so that the tools can be improved.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>Tertiary</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.16</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Member or Admin I want to be able to see some statistics about searches that are being made so that I know how the tool is being used.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Member, Admin</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>Tertiary</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.3</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen I want to see a visualization of topics so that I can understand which topics are important or are currently being discussed.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>Tertiary</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.7</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As an Admin I want to be able to set viewing permissions on a PDF so that I can control if a PDF can be seen by only members or by members and the public.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>Tertiary</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>

<table>
  <tr>
    <th>US.4</th>
    <th></th>
  </tr>
  <tr>
    <td>Story</td>
    <td>As a Citizen I want to see a visualization of committees and participants so that I can see who is in charge of certain issues.</td>
  </tr>
  <tr>
    <td>Involved Actors</td>
    <td>Citizen</td>
  </tr>
  <tr>
    <td>Tests</td>
    <td>
      <ul>
        <li>AC.1 - Acceptance test 1</li>
        <li>AC.2 - Acceptance test 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Priority</td>
    <td>Tertiary</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Proposed</td>
  </tr>
</table>
















<table>
<tbody>
<tr>
<td>ID</td>
<td>Story</td>
<td>Involves Admin</td>
<td>Involves Citizen</td>
<td>Involves Member</td>
<td>Priority</td>
<td>Type</td>
<td>Acceptance Tests</td>
<td>Status</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>US.17</td>
<td>As a Member I want to be able to perform a basic search (containing only 1 key phrase) in less than 5 seconds so that I can find PDFs I need before a meeting begins.</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.18</td>
<td>As a Citizen or Member I want to perform an advanced search (containing several key phrases) in less than 10 seconds so that I can get PDFs that match a very specific set of criteria.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.19</td>
<td>As a Citizen or Member I want to have complete documentation of the search functionalities or query language so that I can learn what I can do to have better searches.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.21</td>
<td>As a Citizen or Member I want to be guided through a complex search so that I can learn to use the more advanced features of the search</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.22</td>
<td>As a Citizen I want to see a short visualization of mention frequency when I perform a search so that I can understand when a topic has gone stale or if it is currently highly mentioned.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>&nbsp;</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.5</td>
<td>As a Citizen or Member I want to view the key information about the entity presented in a box to the right of search results if the search matches an entity. (eg1. Member - Name, Role, Term Start, Term End, Status, Email Address, Faculty, Job Title, committees sits on etc. eg2: Committee - Name, Committee ID, Description, Committee Coordinators Names Etc.)</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.20</td>
<td>As a Citizen or Member I want to be able to access the system from a mobile device presented in a mobile-friendly format so that it is more user-friendly.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.2</td>
<td>As a Member I want to be able to search the full text of all PDFs so that I can find topics that are mentioned anywhere in a document.</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.6</td>
<td>As an Admin I want to be able to add, edit or remove PDFs so that I can control what information is accessible to the public.</td>
<td>Yes</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.8</td>
<td>As a Citizen or Member I want to be able see which committees a member sits on.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.9</td>
<td>As a Citizen or Member I want to be able to make a search from the front page so that I can quickly find PDFs without having to navigate menus.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.10</td>
<td>As a Citizen or Member I want to be able to see synonyms and related topics to my search term. (eg1. ethics - moral, justice, human rights; eg2: Adam - Did you mean Adam Brown or Adam Smith?)</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.11</td>
<td>As a Citizen or Member I want my misspelled search term to be corrected so that I can find the correct topics from any document.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>MVP</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.12</td>
<td>As a Citizen or Member I want to compensate for common input typing errors so that I can find the correct topics from any document. (eg: plant - did you mean planet)</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>Secondary</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.13</td>
<td>As a Citizen or Member I want to be able to see results that are related to the root word/derivative words of my search term so that I can find the exact topic anywhere in a document. (eg. ethics, ethical, ethically)</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Yes</td>
<td>Secondary</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.1</td>
<td>As a Citizen I want to be presented with a list of predefined searches so that I can answer questions without knowing what is available to me yet.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>&nbsp;</td>
<td>Secondary</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.14</td>
<td>As a Member I want to be able to get a list of PDFs that will be relevant to my meetings today so that I can quickly get up to speed for a meeting.</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Tertiary</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.15</td>
<td>As a Citizen I want to be able to tell the governance boards what sort of information I am looking for so that the tools can be improved.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>&nbsp;</td>
<td>Tertiary</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.16</td>
<td>As a Member or Admin I want to be able to see some statistics about searches that are being made so that I know how the tool is being used.</td>
<td>Yes</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>Tertiary</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.3</td>
<td>As a Citizen I want to see a visualization of topics so that I can understand which topics are important or are currently being discussed.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>&nbsp;</td>
<td>Tertiary</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.7</td>
<td>As an Admin I want to be able to set viewing permissions on a PDF so that I can control if a PDF can be seen by only members or by members and the public.</td>
<td>Yes</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Tertiary</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>US.4</td>
<td>As a Citizen I want to see a visualization of committees and participants so that I can see who is in charge of certain issues.</td>
<td>&nbsp;</td>
<td>Yes</td>
<td>&nbsp;</td>
<td>Tertiary</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>Proposed</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
</tbody>
</table>