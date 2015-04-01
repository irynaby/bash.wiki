##**Creating an Alias**
1. Edit the bash profile, by typing:
`vim .bash_profile`
2. Then type `i` to insert.
3. Insert this line:
`alias subl='open -a Sublime Text 2'`
This creates a new shorter version of the longer command. Typing subl will do what’s after the equal sign!
4. Hit the **Escape** key to stop editing.
5. Type `:wq` to save and quit the editor.
6. Type exit to exit the terminal session.
7. Quit Terminal and restart it.
8. Type `subl filename.html `to open the desired file in Sublime Text!
Just type: `subl .bash_profile`