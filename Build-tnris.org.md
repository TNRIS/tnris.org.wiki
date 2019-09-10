### Requirements

First, make sure these things are installed:

 - nodejs `v12.4`
 - npm `v6.9`
 - gulp (`npm install -g gulp`)

### Setup

To get the build and front-end dependences, run these commands from base
directory of the repository:

 - `npm install`
 - may need to run `npm rebuild node-sass`

### Usage

* `npm run dev` to build and run the site locally. Run command from the base directory of the repository. Then visit [http://localhost:8000/](http://localhost:8000/) to see the page. Any files in
the `scss` directory that end in `.scss` will be converted to corresponding file
in the `css` directory. For example `scss/tnris.scss` -> `css/tnris.css`
* `npm run dist` to do a production build of the site. The output static site will be dumped into the `.dist` folder.

If you're looking to edit some content, see our [editing
documentation](doc/EDITING.md).
