Priority:    1 = must do,    2 = should do,    3 = could do

Risk Level: L = Low, M = Medium, H = High

ID means the user story sequential number listed in the project part 1, Ex. ID 8 means no. 8 user story, 8.1 means the first helper story to implement no.8
At the meantime, any issue with ID 0, listed in the projects, means special issue just appear

Estimated Size: 1-8 (story point)


| ID | Story | Estimated Size | Priority | Comment/Rationale | Risk Level |
| --- | --- | --- | --- | --- | --- |
| 1 | As an author I want to make public posts.| 5 | 1 | To help the author post the information, we must build the necessary framework first, divided into smaller user stories. | H |
| 2 | As an author I want to edit public posts. | 1 | 1 | To help the author to edit the information by themselves, finish after the id 1 | L |
| 3 | As an author, posts I create can link to images.| 1 | 1 | help author to add more details, without redundant steps, IMG tags should work| L |
| 4 | As an author, posts I create can be images. | 8 | 1 | Allowed user post other format information  | L |
| 5 | As a server admin, images can be hosted on my server. | 1 | 1 | To enable images to present in HTML. | L |
| 6 | As an author, posts I create can be private to another author | 3 | 1 | Design for the privacy issues, We can set the flag according to accessibility to block a specific group.| M |
| 7 | As an author, posts I create can be private to my friends | 3 | 1 | Design for the privacy issues, We can set the flag according to accessibility to block a specific group. | L |
| 8 | As an author, I can share other author’s public posts | 4 | 1 | Help authors communicate easily, but we need to design a chat window for this feature.| L |
| 9 | As an author, I can re-share other author’s friend posts to my friends | 1 | 1 | Like the feature is sharing to others, If an author can see a post, he should send it to someone else that is his friend (they follow him).| L |
| 10 | As an author, posts I make can be in simple plain text | 1 | 1 | To be able to make a sample post, this is the primary design feature.| L |
| 11 | As an author, posts I make can be in Common-Mark | 3 | 2 |More comfortable for the user to follow the common markdown format | M |
| 12 | As an author, I want a consistent identity per server | 2 | 2 |An excellent way to keep security and help others recognize it; we can solve it later| L |
| 13 | As a server admin, I want to host multiple authors on my server | 7 | 1 | To be able to provide services to multiple authors.| L |
| 14 | As a server admin, I want to share public images with users on other servers. | 3 | 2 | To allow public image interaction between servers. | L |
| 15 | As an author, I want to pull in my GitHub activity to my “stream”, divided into smaller user story listed at the end | 3 | 1 | This is design for user to track their activity to their stream timeline. Also, we should be able to track data from GitHub.| L |
| 16 | As an author, I want to post posts to my “stream” | 4 | 1 | This is the base feature for the author to post their timeline on the stream page.| L |
| 17 | As an author, I want to delete my own public posts.| 2 | 1 | The author could delete their original post from the database.| L |
| 18 | As an author, I want to befriend local authors | 2 | 1 |Authors need to add friends with other authors, and they accept the friend request, Follow means friend another author without an accept friend request.| M |
| 19 | As an author, I want to befriend remote authors. | 2 | 2 | This is the next fundamental interaction with the other group's server.| H |
| 20 | As an author, I want to feel safe about sharing images and posts with my friends – images shared to friends should only be visible to friends. [public images are public] | 5 | 1 | To protect the author's privacy.| M |
| 21 | As an author, when someone sends me a friends only-post I want to see the likes. | 2 | 1 | Base feature for database track likes number. | M |
| 22 | As an author, comments on friend posts are private only to me the original author. | 3 | 1 | The original author and the commenter can read the comment. | L |
| 23 | As an author, I want un-befriend local and remote authors | 4 | 1 | The fundamental feature design for add/delete friend feature, divided into smaller user story listed at the end | H |
| 24 | As an author, I want to be able to use my web-browser to manage my profile | 5 | 1 | User can edit their profile information once they log into their account, divided into shorter user story listed at the end | H |
| 25 | As an author, I want to be able to use my web-browser to manage/author my posts | 2 | 1 | Update new posts to the database | L |
| 26 | As a server admin, I want to be able add, modify, and remove authors. | 1 | 1 | To be able to add new authors, modify current authors, delete authors | L |
| 27 | As a server admin, I want to OPTIONALLY be able allow users to sign up but require my OK to finally be on my server | 1 | 1 | Server admin reserves the right to add new authors and reject any user registration. | L |
| 28 | As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends. | 2 | 1 | This is to avoid too much loading and help the web run faster.  | M |
| 29 | As a server admin, I want a restful interface for most operations | 1 | 1 | A good interface should look pleasant and restful, and most things should be easy to operate to improve user experience.| L |
| 30 | As an author, other authors cannot modify my public post | 2 | 1 | This is the basis for checking the authors' identity before the author takes action.| L |
| 31 | As an author, other authors cannot modify my shared to friends post. | 2 | 1 | Similar to id 30, only creator author can modify their post among authors. | L |
| 32 | As an author, I want to comment on posts that I can access | 1 | 1 |Authors should be able to comment on other posts.| L |
| 33 | As an author, I want to like posts that I can access | 2 | 1 | This is a similar requirement with 1.1 | L |
| 34 | As an author, my server will know about my friends | 2 | 1 | The fundamental requirement for authors set visibility and chat.| L |
| 35 | As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend. | 2 | 1 | If two authors follow each other, count as friends, once they accept the friend request, auto-follow each other. PS: I don't want fake friends who don't care about me. | L |
| 36 | As an author, I want to know if I have friend requests. | 2 | 1 | Author will add friend/follow request, once they agree with it | L |
| 37 | As an author I should be able to browse the public posts of everyone | 1 | 1 | There should be a channel that everyone can share the post on it.| M |
| 38 | As a server admin, I want to be able to add nodes to share with | 1 | 2 |To allow the server admin to stop interaction with other resources whenever there is a need.| M |
| 39 | As a server admin, I want to be able to remove nodes and stop sharing with them. | 1 | 2 | To allow the server admin to stop interaction with other resources whenever there is a need | M |
| 40 | As a server admin, I can limit nodes connecting to me via authentication. | 1 | 2 |This is to enhance the security issues through authentication to disable interaction with any unidentified resources.| M |
| 41 | As a server admin, node to node connections can be authenticated with HTTP Basic Auth  | 3 | 2 |This is a way to implement the authentication of the node to node connections.| M |
| 42 | As a server admin, I can disable the node to node interfaces for connections that are not authenticated!| 3 | 2 |For security concerns, unauthenticated resources are disabled to protect authors' privacy.| M |
| 43 |As an author, I want to be able to make posts that are unlisted, that are publicly shareable by URI alone (or for embedding images)| 2 | 1 |This mystery post only readable by share URI and not listed anywhere | L |
| 1.1 |As a author i want to have a template when creating a post  | 2 | 1 | we need to have feature likes, accessibility public/private/friends only, title, source, origin, content, author, comments, likes, accessibility; Several of them shall not appear when creating a post. | L |
| 8.1 |As a author i want to have a chat window, with others (optional) | 2 | 3 |helper feature design for user story No.8| L |
| 15.1 |As a author i want to have a stream page  | 2 | 1 | for user story No.15, authors need a stream page to track their activities| L |
| 23.1 |As a author i want to have a descent friends management feature | 3 | 1 |Be able to help the author add/delete friends' labels to other authors and link to the database. | L |
| 24.1 | As an author, I want to be sign up | 1 | 1 |Users can sign up for their account.| L |
| 24.2 | As an author, I want to be log in to the account | 1 | 1 |Users can log in to their account.| L |
| 24.3 | As an author, I want to log out | 1 | 1 |Users can log out of their account.| L |
| 24.4 | As an author, I want to be able fill up basic information, while sign up | 1 | 1 |Save users time, and we can link to the profile page to save time.| L |






Total Story Point:  120

Half-way point: 120 / 2 = 60 -> 60 (story point)