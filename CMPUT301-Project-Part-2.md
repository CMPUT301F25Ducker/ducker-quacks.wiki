## User Interface Mockups and Story Board Interface

Our complete UI design and interactive prototypes demonstrate the user flow across all three main user roles in our application. 

### Interactive Prototype
You can explore our full interactive prototype and detailed design on Figma:
**[View Complete UI Design and Prototype](https://www.figma.com/design/Z5DoPnLCSFLIKAF0BKwZkW/301-Project?node-id=0-1&m=dev&t=W6xtrOILcoEZOFJP-1)**

### User Interface Overview by Role

Below are overview images for each user role. Click on any image to view the full-resolution version:

**Entrant and Login Interface** <br></br>
[![Entrant and Login UI](https://drive.google.com/thumbnail?id=1Od0lF_pDbbrD0JgJzqetiLedvKeLJMPh)](https://drive.google.com/file/d/1Od0lF_pDbbrD0JgJzqetiLedvKeLJMPh/view?usp=sharing)

**Admin Interface** <br></br>
[![Admin UI](https://drive.google.com/thumbnail?id=1flUc7ebANBGBYsEuZxBt1_oapdQ1gLt-)](https://drive.google.com/file/d/1flUc7ebANBGBYsEuZxBt1_oapdQ1gLt-/view?usp=sharing)

**Organizer Interface** <br></br>
[![Organizer UI](https://drive.google.com/thumbnail?id=1evvW_XC62Tw_aYT8aI2ti3gTH7m_N6mW)](https://drive.google.com/file/d/1evvW_XC62Tw_aYT8aI2ti3gTH7m_N6mW/view?usp=sharing)


***

# CRC Cards
These CRC Cards represent the classes which make up the DuckDuckGoose app

The draw.io project can be accessed [here](https://drive.google.com/file/d/1ybb41HurfBBnOUF6_spD4rceESM7l95g/view) 

## Invitation
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Track invite status (accepted, declined, canceled) | 1. User (entrant) |
| 2. Notify entrant of invitation | 2. Event |
| 3. Allow user to accept or reject | 3. Lottery |
| 4. Trigger replacement selection on decline | 4. Notification |

## Event Poster
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Store event poster image | 1. Event |
| 2. Be uploaded to events | 2. User (Organizer, Admin) |
| 3. Be updated | 3. User |
| 4. Be removed by admins | 4. Notification |

## System Log
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Record notification history | 1. Notification |
| 2. Be reviewed by admin | 2. User (Admin) |

## Entrant
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Join waiting list | 1. User |
| 2. Leave waiting list | 2. Waiting List |
| 3. View Event History | 3. Event |
| 4. Accept or decline invitations | 4. Invitation |
| 5. Track selection status | 5. Notification |
| 6. Register/unregister for events | 6. Lottery |

## Event
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Store event details | 1. User (Organizer) |
| 2. Generate unique QR code | 2. QR Code |
| 3. Track registration period | 3. Event Poster |
| 4. Hold event poster | 4. Waiting List |
| 5. Have ability to set geolocation requirements | 5. Map |
| 6. Provide event information to users | 6. Entrant |
| 7. Be created and moved | 7. Invitations |

## User
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Register for system | 1. Event |
| 2. Provide for update | 2. Notification |
| 3. Personal Information | 3. Profile |
| 4. Browse and filter events | 4. Mobile Application |
| 5. Mobile Application | 5. Mobile Application |

## Mobile Application
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Identify users by device | 1. User |
| 2. Scan QR codes | 2. QR Code |
| 3. Handle communication with Firebase | 3. Event |
| 4. Track Entrant Locations | 4. Lottery |
| 5. Provide user interface | 5. Pooling System |
| 6. Handle user authentication | — |

## Notification
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Send status updates and confirmations to users | 1. Entrant |
| 2. Notify entrants of selection or replacement | 2. System Log |
| 3. Log messages in the log for review | 3. Invitation |
| — | 4. Mobile Application |
| — | 5. User |

## Lottery
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Sample specified number of attendees | 1. Waiting List |
| 2. Select entrants from waiting list | 2. Entrant |
| 3. Draw replacement applicants | 3. Pooling System |
| 4. Determine winners and losers | 4. Invitation |
| 5. Trigger selection notifications | 5. Notification |

## QR Code
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Link to Event details | 1. User |
| 2. Be generated for events | 2. Event |
| 3. Be scanned for entrants | 3. Mobile Application |
| 4. Display Event Information | — |

## Map
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Store and display event geolocation data | 1. Event |
| 2. Show user and event locations within the app | 2. User (Organizer and Entrant) |
| 3. Filter events by distance | 3. Waiting List |

## Pooling System
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Maintain pool of replacement applicants | 1. Lottery |
| 2. Provide replacement when Invitation declined | 2. Waiting List |
| 3. Track available replacements | 3. Invitation |
| — | 4. Mobile Application |

## Waiting List hello
| **Responsibilities** | **Collaborators** |
|------------------------|------------------|
| 1. Accept Entrants joining | 1. Event |
| 2. Remove entrants leaving | 2. User (Entrant) |
| 3. Track number of entrants | 3. Lottery |
| 4. Enforce optional entrant limit | 4. Map |
| 5. Provide entrant count | — |