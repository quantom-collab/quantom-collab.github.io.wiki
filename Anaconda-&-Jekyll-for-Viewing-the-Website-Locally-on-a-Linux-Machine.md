1. Create a Conda environment. Let's name it `ruby-jekyll` here. (`mamba` is a variant of `conda`. You can also use `conda` with the `conda-forge` channel to replace `mamba` here.)
   ```
   $ mamba create -n ruby-jekyll python=3 ruby gxx_linux-64
   ```

2. Activate the Conda environment
   ```
   $ mamba activate ruby-jekyll
   ```

3. Get into the folder of this repository (and switch to whatever branch you want to view)
   ```
   $ cd quantom-collab.io
   $ git checkout <branch>
   ```

4. Install the Ruby dependencies required for this website
   ```
   $ bundle install
   ```

5. Render the website and start the web server
   ```
   $ bundle exec jekyll serve
   ```

6. Open the local website in the browser: `http://127.0.0.1:4000/quantom-collab.github.io/`