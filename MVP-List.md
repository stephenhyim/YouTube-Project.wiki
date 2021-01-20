Youtube is a Youtube clone, where logged-in users can upload videos as well as like, dislike, and comment on other videos within the YouTube community. All users regardless of being logged-in will be able to playback and search for videos. 

1. Hosting on Heroku (01/19/21, 1 day)
2. New account creation, login, guest/demo login, landing page, and user page (01/20/21, 4 days)
    - Create a nav bar on the top of the page (same nav bar on every page) 
        - When logged out - nav bar will contain index page button / widget (to see all videos), search bar, create new video widget, sign in button
        - When logged in - nav bar will contain index page button / widget (to see all videos), search bar, create new video widget, user profile button (user/1)
    - Sign-In button / Demo Login
        - Will bring up a form with an email address and pw text input as well as a prefilled login/pw for guests to easily demo
        - Will have a Create Account link in the form that takes you to another form to fill in - first name, last name, email address, and password
        - Backend auth process  
    - Landing Page
        - Will have the nav bar on top and index page of all videos 
        - Display flexbox with space between (4 videos per row)  
    - User Features
        - Auth process 
        - Logged Out Users
            - Will be able to view all videos but unable to comment or like videos and comments
        - Logged In Users
            - Will be able to view all videos and comment or like videos and comments
    - User Page
        - Will have a featured video with its title, views, video uploaded and description to its right
        - Below that will show all videos the specific user uploaded under category "Uploads"

3. Video upload and playback (01/22/21, 2 days)
    - Click the create video widget and leads to the user page (user/1)
    - Popup to Drag and Drop video or Select Files Button to upload video to the database
    - After video uploads will take you back to the user page
    - After clicking into the video, it will take you to that specific video to play (video/1)
    - Video page will have same nav ontop, title, and like/dislike widget/buttons
    - Video uploader(user) thumbnail and link to user page
    - Comment section below
    - Other videos nav bar on right side (same hover effect)
4. Likes/dislikes (01/24/21, 1 days)
    - Video Page
        
        - User can like and dislike videos
        - Two widgets (thumbs up and thumbs down)
        - Count set to 0, onclick event to increment by 1 - only 1 like or dislike per User
5. Comments (01/26/21, 1 days)
    - Comment Box
        - Comment box underneath video / title / description
        - User icon (thumbnail) with text box (default = "Add a public comment...")
        - Comment counter 
    - Comment Likes
        - Count set to 0, onclick event to increment by 1 - only 1 like or dislike per User
    - Subcomments
        - User can comment on other Users comment
        - Subcomments will be nested under main comment and available to see all via expand all (blue down arrow)
6. Search (01/28/21, 1 day)
    - text box will greyed out "Search"
    - magnifying glass widget on top of button (on click) to search videos from the database 
        - query database for video titles that include words
        - Will use ActiveRecord queries or SQL (%LIKE%) to find videos based on title and category
7. Production README (01/29/21, 0.5 days)
8. Bonus - Number of plays (views)
    - Views and uploaded timestamp between title/description container and comments container
    - Everytime someone opens the video page (videos/1) the counter will increment by 1 (limit to only 1 view per User)
9. Bonus - Upvotes/downvotes for comments
    - User can like other Users comments
    - Two widgets (thumbs up and thumbs down)
    - count set to 0, onclick event to increment by 1 - only 1 like or dislike per User
10. Bonus - Video play on hover feature 
    - All videos will have a hover feature
    - Other videos in nav bar on right side (same hover effect)