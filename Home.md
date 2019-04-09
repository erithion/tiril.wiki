### Alpha

* Siril 
  * Tools
    * [x] Add creation of [SmartBooks](https://play.google.com/store/apps/details?id=com.kursx.smartbook&hl=en)
    * [ ] Both an original and a translation of the smartbook should be opened and edited in one editor with color highlighting  
    * [ ] Add opening/editing of an existing smartbook
  * Export
    * [ ] Introduce a sed-like syntax in export pages to format the output at will
  * [ ] Move UI to a standalone Electron-app
  * [ ] Implement the server as an OS daemon
    
* Viril
  * [ ] Extended phrases selection
  * [ ] Fix SubRip synchronization issues
  * [ ] Add Options for default language settings
* Web agent
  * [ ] Opera
    * [ ] Add [NRK](https://tv.nrksuper.no/utland) subtitles support

### Backlog

* Siril server
  * Tools
    * [ ] Save the last session of smartbook editing
  * [ ] Add Haskell Conduit HTTP streams to parse dictionaries on-demand and speed up UI page show ups
  * [ ] Research: Consider FRP model of Threepenny GUI and evaluate if it would  reduce the amount of type-unsafe Javascript on UI-side.
  * Dictionaries
    * [ ] Gaeilge support: add [Teanglann](https://www.teanglann.ie/) parser
    * [ ] Norsk bokmål support: add [bøyningsformer](http://inger.uib.no/perl/search/search.cgi?appid=72&tabid=1106) parser
  * Export
    * [ ] Implement exporting to [Anki](https://apps.ankiweb.net)
    * [ ] Add single word editing
  * [ ] Add Activity page
* Viril agent
  * [ ] Add ASS/SSA subitles support
  * [ ] Mouse selection support
  * [ ] Add Options to control keyboard shortcuts etc
  * [ ] Siril no-connection screen logo
* Web agent
  * [ ] Opera
  * [ ] Chrome
  * [ ] Firefox
  * [ ] Saving Duolingo forum's notes with tags and searching
* Android agent (daemon)
  * [ ] [SmartBook library](http://smart-book.net) requests: intercept and allow to choose between a local books storage and the default one
* Linux build  
