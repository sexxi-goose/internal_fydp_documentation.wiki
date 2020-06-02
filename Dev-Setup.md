# Using the CSC servers

`ssh <username>@hfcs.csclub.uwaterloo.ca`

`ssh <username>@carbonated-water.csclub.uwaterloo.ca`

# Building and Running the Rust Compiler

`git clone https://github.com/sexxi-goose/rust.git` or `git@github.com:sexxi-goose/rust.git`

Follow the instructions outlined in the [rustc-dev-guide](https://rustc-dev-guide.rust-lang.org/building/how-to-build-and-run.html)

Before building, format your code to Rust Community Standards:
`./x.py fmt`

To build using parallel processes: 
`./x.py build -j[#Number of parallel processes]`

To do incremental builds (this might require more storage space):
`./x.py build -i`

Run the test suite
`./x.py test`

# Keeping the connection alive

If you are intending to ssh into a remote computer, you will likely face the problem of being disconnected. You can prevent this from happening by using tools such a [tmux](https://github.com/tmux/tmux/wiki) or [screen](https://www.gnu.org/software/screen/manual/screen.html). This means ssh then use the tool not the opposite.

To use `tmux`

```sh
# Create a named screen session
tmux new -s<name of the session>

# Do your work
# More work

# Oops connection disconnected!
# ssh again to the server

# List all active screen sessions
tmux ls

# Reattach to a screen session
tmux attach -t<session name>
```


To use `screen`

```sh
# Create a named screen session
screen -S <name of the session>

# Do your work
# More work

# Oops connection disconnected!
# ssh again to the server

# List all active screen sessions
screen -ls

# Reattach to a screen session
screen -r <session name>
```

# Searching the codebase

`ripgrep` is great. 

## Install 
Mac: `brew install ripgrep`.

Ubuntu: `sudo snap install ripgrep --classic`.

It is available on `hfcs`.

## Use
`rg <search string>`

If the search string is regex or contains space, make sure to put them in double quotes. 

By default ripgrep recursively searches all folders, but you can provide file pattern for current directory.

Eg: 
`rg <search string> *.txt`: to search txt files.

### Getting more context from search results
```sh
rg -A5 "<regex>" # prints 5 lines after your search result along with the matching line
rg -B5 "<regex>" # prints 5 lines before your search result along with the matching line
rg -C5 "<regex>" # prints 5 lines before and 5 line after your search result along with the matching line
```

Fun fact: `rg` uses Rust's regex crate. 