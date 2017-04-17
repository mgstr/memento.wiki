* utility should work with several files to allow grouping info by category
  * rename data file from 'memento.data' into '*.memento' files
  * utility should be able to show the list of memento files
    * make first comment is a file comment, to describe that files
  * add @file command line options to allow filter based on the data file name
* add '*.memento.remote' files that will be a reference to remote '*.memento' files accessible by GIT / HTT
* add integration with Telegram bot
* add GUI version based on [Electron](https://electron.atom.io/)
* re-write a perl POC version in Go to make all-in-one executable for Windows, Linux