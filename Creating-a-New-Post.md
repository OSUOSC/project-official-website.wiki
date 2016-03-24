execute the following script to automate the process:
  ```bash
    ruby _helpers/newPost.rb
  ```
  
  **Posts that do not follow this template will be rejected**
  
  **TIP:** the date in the post filename (i.e. `_posts/2016-03-16-foo_bar.md`) is the publication date **not** the meeting date
  
Meeting announcements **must** contain the following information:
    - meeting time
    - building and room number
    - meeting topic
    - topic description
  
  when sharing email addresses in posts, refer to the following snippet:
  ```md
    [officers@opensource.osu.edu](mailto:officers@opensource.osu.edu)
  ```


#### Attaching presenations
  
  If you wish to provide a link to your presentation in your post (we suggest `.pdf`)
  save your document with the *exact* same filename convention.

  For example if I created `_post/2015-11-12-my-post.md`
  the presentation slides/document would be: `downloads/presentations/2015-11-12-my-post.pdf`

  To embed a presentation link into the related post use the following:
  ```md
    [downloaded here]({{ site.baseurl }}/downloads/presentations/{{ page.path | remove: "_posts/" | replace: '.md', '.pdf' }})