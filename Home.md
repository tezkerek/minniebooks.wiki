MinnieBooks is a web app allowing you to track your and your friends' reading, and to discover new books.

The site can be used without an account to search for books, view details about them and their authors, and read reviews posted by others.

Creating an account provides access to some extra features, such as tracking the books you're reading, posting reviews, adding friends to whom you can recommend books, and seeing what your friends are up to on the site.

### Stack
The backend is implemented in Django, together with Django Rest Framework. The data is stored in a relational database.

The client is written in React, served by a Next.js server to take advantage of Server Side Rendering. Some components from MUI, such as `Card`, `Slider`, `TextField`, are present throughout the pages.