### Fork, then clone the repo:
  ```bash
    git clone git@github.com:your-username/open-source-club-website.git
    cd open-source-club-website
  ```

--

### Dependencies:
  - ruby `v2.2.3`
  - node.js `v4.2.6`
  
--

### Set up your machine:
  ```
  ./init.sh
  ```

--

### Build site locally and run development server:
  ```bash
    grunt serve
    # once compiled the site will be accessible at localhost:4040
  ```

##### OR
  
### Build site locally:
  ```
    grunt build
  ```
  
##### Specify Environment

currently there are three different environments

  - production
    - assets are automatically minified/compressed
    - the jekyll baseurl is set to an empty string
  - staging
    - assets are automatically minified/compressed
    - the jekyll baseurl is set to our github repository name
  - development
    - assets are uncompressed
    - the jekyll baseurl is set to an empty string

the default behavior is to set the environment to `development`

to build the site in a different environment use the following parameter: `--env=myEnvironment`  

Example

  ```bash
  grunt build --env=staging
  # or
  grunt build --env=production
  # or
  grunt serve --env=staging
  # you get the idea . . .
  ```