# Update Events

# Adding Events
1. Download the square (Instagram) marketing graphic from the CSSA Design Chair's Google Drive Folder
2. Add the image to the folder `src/img/events/<quarterYear>`
    * Follow the PascalCase naming conventions (like camelCase but start with a capital letter)
    * Ex: `src/img/events/spring2021/SummerWorkshop.png`
3. Add the event to the website
    * In the upcoming events data, `src/components/data/events/upcomingEventsData.js`, add the new event in the following format.
    ```js
    {
        id: 2,
        name: "Mock Interviews",
        description: "",
        date: "Wed, 5/19/2021",
        img: "spring2021/MockInterviewWorkshop.png",
        url: "https://fb.me/e/QtSFsbcI",
    },
    ```
    * Make sure every `id` is unique
    * The `description` field is not populated on the website yet, but might be useful later.
    * `img` field is the path to the event image, take note that you do not need to include the `src/img/events/` part in the path
    * `url` is the link to the Facebook event
4. Commit the new event to the repo
    * `git add .`
    * `git commit -m "added <event name>"
    * `git push origin master`
5. Deploy the website
   * `npm run deploy`

# Previous Events