# Using the CSC servers

`ssh <username>@hfcs.csclub.uwaterloo.ca`

# Building and Running the Rust Compiler

`git clone https://github.com/sexxi-goose/rust.git` or `git@github.com:sexxi-goose/rust.git`

Follow the instructions outlined in the [rustc-dev-guide](https://rustc-dev-guide.rust-lang.org/building/how-to-build-and-run.html)

To run parallel processes: 
`./x.py -j[#Number of parallel processes]`

# Keeping the connection alive

If you are intending to ssh into a remote computer, you will likely face the problem of being disconnected. You can prevent this from happening by using tools such a [tmux](https://github.com/tmux/tmux/wiki)
