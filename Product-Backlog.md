Priority:    1 = must do,    2 = should do,    3 = could do

Risk Level: L = Low, M = Medium, H = High

ID means the user story sequential number listed in the project part 1, Ex. ID 8 means no 8 user story, 8.1 means the first helper story to implement no.8

Italic means  we can do it in the project part 2.

Estimated Size: 1, 2, 3, 5, 8 (story point)

| ID | Story | Estimated Size | Priority | Comment/Rationale | Risk Level |
| --- | --- | --- | --- | --- | --- |
| 1 | As an author I want to make public posts.| 5 | 1 | To help the author to post the information, we must build the basic frame work first | H |
| 2 | As an author I want to edit public posts. | 1 | 1 | To help the author to edit  the information by themselves, finish after the id 1 | L |
| 3 | As an author, posts I create can link to images.| 1 | 1 | help author to add more information, without redundant steps , img tags should work| L |
| 4 | As an author, posts I create can be images. | 2 | 1 | allowed user post other format information  | L |
| 5 | As a server admin, images can be hosted on my server. | 5 | 1 | Help rider and driver contact each other | M |
| 6 | As an author, posts I create can be private to another author | 3 | 1 | Design for the privacy issues, Considering add visible column name in DB, Public or private | M |
| 7 | As an author, posts I create can be private to my friends | 3 | 1 | Design for the privacy issues,  We can set label to block specific group | L |
| 8 | As an author, I can share other author’s public posts | 4 | 1 | Help authors to communicate each others easily, but we need to design a chat window for this feature   | L |
| 9 | As an author, I can re-share other author’s friend posts to my friends | 1 | 1 | similar to the feature sharing to others, If author can see a post he should be able to send it to someone else that is his friend (they follows him).  | L |
| 10 | As an author, posts I make can be in simple plain text | 1 | 1 |  To be able to make basic post, this is the basic design feature | L |
| 11 | As an author, posts I make can be in CommonMark | 3 | 1 | Easier for user to follow the format  | M |
| _12_ | As an author, I want a consistent identity per server | 2 | 1 | Good way to keep security, and help others recognizes it, We can solve it later  | L |
| 13 | As a server admin, I want to host multiple authors on my server | 2 | 1 | To be able to cancel the request before any driver accept the request | M |
| 14 | As a server admin, I want to share public images with users on other servers. | 3 | 2 | With password unshown, may need personal /driver info storage. Create a new account is the base requirement | L |
| 15 | As an author, I want to pull in my github activity to my “stream” | 3 | 2 | this is the base for user to start the app within his/her account| L |
| 16 | As an author, I want to post posts to my “stream” | 2 | 2 | Database for Driver/ Customer, unique is required for them to log in without confict| L |
| 17 | As an author, I want to delete my own public posts.| 2 | 2 | which can save the user time. Set the view to clickable  | L |
| 18 | As an author, I want to befriend local authors | 2 | 2 |  Rider need to know their current status. Make the status is readable by getter | M |
| 19 | As an author, I want to befriend remote authors. | 2 | 2 | estimate fare according to the distance of the ride | H |
| 20 | As an author, I want to feel safe about sharing images and posts with my friends – images shared to friends should only be visible to friends. [public images are public] | 5 | 2 | To prevent the situation of disconnected to the internet   | M |
| 21 | As an author, when someone sends me a friends only-post I want to see the likes. | 5 | 2 | To prevent the situation of disconnected to the internet   | M |
| 22 | As an author, comments on friend posts are private only to me the original author. | 8 | 2 | to be able to find the route using google map package and preview the selected location on the map | H |
| 23 | As an author, I want un-befriend local and remote authors | 8 | 2 | to be able to know the location of the request so that the driver can decide whether or not accept the request | H |
| 24 | As an author, I want to be able to use my web-browser to manage my profile | 1 | 3 | User can edit their contact information once they changing their phone number or for new registration  | L |
| 25 | As an author, I want to be able to use my web-browser to manage/author my posts | 1 | 3 | Add new rating to database | L |
| 26 | As a server admin, I want to be able add, modify, and remove authors. | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 27 | As a server admin, I want to OPTIONALLY be able allow users to sign up but require my OK to finally be on my server | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 28 | As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends. | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 29 | As a server admin, I want a restful interface for most operations | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 30 | As an author, other authors cannot modify my public post | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 31 | As an author, other authors cannot modify my shared to friends post. | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 32 | As an author, I want to comment on posts that I can access | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 33 | As an author, I want to like posts that I can access | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 34 | As an author, my server will know about my friends | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 35 | As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend. | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 36 | As an author, I want to know if I have friend requests. | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 37 | As an author I should be able to browse the public posts of everyone | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 38 | As a server admin, I want to be able to add nodes to share with | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 39 | As a server admin, I want to be able to remove nodes and stop sharing with them. | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 40 | As a server admin, I can limit nodes connecting to me via authentication. | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 41 | As a server admin, node to node connections can be authenticated with HTTP Basic Auth  | 2 | 3 | this is the base for user to start the app within his/her account | L |
| 41 | As a server admin, I can disable the node to node interfaces for connections that are not authenticated!| 2 | 3 | this is the base for user to start the app within his/her account | L |
| 42 |As an author, I want to be able to make posts that are unlisted, that are publicly shareable by URI alone (or for embedding images)| 2 | 3 | this is the base for user to start the app within his/her account | L |
| 8.1 |As a author i want to have a chat window, with others | 2 | 1 | helper feature design for user story No.8 | L |






Total Story Point: 93

Half-way point: 93 / 2 = 46.5 -> 47 (story point)