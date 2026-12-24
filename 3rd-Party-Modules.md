- [Notes for Module Creators](#module-creators)
- [Module List](#module-list) organized into categories
  - [Calendar](#calendar)
  - [Development / Core MagicMirror²](#development--core-magicmirror)
  - [Education](#education)
  - [Entertainment / Misc](#entertainment--misc)
  - [Finance](#finance)
  - [Health](#health)
  - [News / Information](#news--information)
  - [Productivity](#productivity)
  - [Religion](#religion)
  - [Sports](#sports)
  - [Transport / Travel](#transport--travel)
  - [Utility / IoT / 3rd Party / Integration](#utility--iot--3rd-party--integration)
  - [Voice Control](#voice-control)
  - [Weather](#weather)
    - [Weather Themes](#weather-themes)
- [Outdated Modules](#outdated-modules)

## Module Creators

There is always a need for more modules. Check out the [forum](https://forum.magicmirror.builders/category/9/requests) to see what people are requesting.

### Create your own module

If you want to build your own modules, check out the [MagicMirror² Module Development Documentation](https://docs.magicmirror.builders/development/introduction.html).

When you're done, just edit this page and add your module to the list!

Don't forget to present your module in the [forum](https://forum.magicmirror.builders/category/5/modules).

### General Advice

We highly recommend you to include the following information in your README file:

- A high quality screenshot of your working module.
- A short, one sentence, clear description what it does.
- What external APIs it depend on, including web links to those
- Whether the API/request require a key and the user limitations of those. (Is it free?)
- What is the current development status (WIP, searching for new maintainer or abandoned).

## Module List

The following modules are maintained by their respective authors. If you have a GitHub account, don't forget [to star ⭐](https://docs.github.com/en/get-started/exploring-projects-on-github/saving-repositories-with-stars#starring-a-repository) the modules you like!

[Here](https://modules.magicmirror.builders/) you can find another list based on this official list, but supplemented with screenshots and a search function.

### Calendar

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-Cal](https://github.com/cowboysdude/MMM-Cal) |Cowboysdude |US holidays and birthdays with day countdowns. No API key, no npm install. |
|[MMM-CalDAV](https://github.com/MMRIZE/MMM-CalDAV) |MMRIZE |CalDav Parser to convert to iCal format. |
|[MMM-CalendarAwareCountdown](https://github.com/spitzlbergerj/MMM-CalendarAwareCountdown) |[spitzlbergerj](https://github.com/spitzlbergerj) |Calendar-aware multi-countdowns with calendar days, regional working days, selected weekdays, public holidays, and configurable excluded dates. |
|[MMM-CalendarExt2](https://github.com/MagicMirrorModules/MMM-CalendarExt2) |klaernie & KristjanESPERANTO |Extended calendar with 10+ view types (agenda, timeline, upcoming, current events), attendee display, and extensive customization options. |
|[MMM-CalendarExt3](https://github.com/MMRIZE/MMM-CalendarExt3) |MMRIZE |Lightweight calendar with week/month views, weather integration, and interactive popovers. |
|[MMM-CalendarExt3Agenda](https://github.com/MMRIZE/MMM-CalendarExt3Agenda) |MMRIZE |Extended calendar and event view. Show calendar as agenda. |
|[MMM-CalendarExt3Journal](https://github.com/MMRIZE/MMM-CalendarExt3Journal) |MMRIZE |Presenting events as daily/weekly journal style. |
|[MMM-CalendarExt3Timeline](https://github.com/MMRIZE/MMM-CalendarExt3Timeline) |MMRIZE |Extended calendar and event view. Show calendar timeline. |
|[MMM-CalendarExtMiniMonth](https://github.com/MagicMirrorModules/MMM-CalendarExtMiniMonth) |klaernie |Display mini month calendar. Works with the default `calendar` module or `MMM-CalendarExt2`. |
|[MMM-CalendarExtPlan](https://github.com/MagicMirrorModules/MMM-CalendarExtPlan) |klaernie |Display daily plan by criteria. This is a plugin module for `MMM-CalendarExt2`. |
|[MMM-CalendarExtTimeline](https://github.com/MagicMirrorModules/MMM-CalendarExtTimeline) |klaernie |Display current timeline schedules. Works with the default `calendar` module or `MMM-CalendarExt2`. |
|[MMM-CalendarExtWeekly](https://github.com/xtnh/MMM-CalendarExtWeekly) |xtnh |Shows your calendar events in week columns (the current week and the following ones, side by side). Works with the default `calendar` module. |
|[MMM-CalendarforSignage](https://github.com/Ryuto-dev/MMM-CalendarforSignage) |Ryuto-dev |Shows shared iCal (.ics) calendars as a full-screen month wall calendar for digital signage. |
|[MMM-CalendarLegend](https://github.com/ex247/MMM-CalendarLegend) |ex247 |Displays a clean legend/key for your configured calendar feeds. |
|[MMM-CalendarTodayTomorrow](https://github.com/qunu/MMM-CalendarTodayTomorrow) |qunu |This calendar module functions the same as the default calendar app, but it only displays Today and Tomorrows events. |
|[MMM-CardDavBirthdaysProvider](https://github.com/ulrichwisser/MMM-CardDavBirthdaysProvider) |Ulrich Wisser |Birthday calendar from your CardDav contacts. |
|[MMM-DaysOff](https://github.com/AliceNewsum/MMM-DaysOff) |AliceNewsum |Parses a Google Calendar iCal feed for events tagged with people's initials (e.g. [A], [M], [A&M]) to display upcoming days off. Makes it easy to see shared vs individual days off for household planning. |
|[MMM-FamilyAgenda](https://github.com/ago1776/MMM-FamilyAgenda) |ago1776 |Compact family agenda on top of the default calendar module — events grouped by day with semantic emojis, participant avatars and optional per-event weather (needs an OpenWeather API key). |
|[MMM-FamilyWeekCalendar](https://github.com/pixxelfriend/MMM-FamilyWeekCalendar) |pixxelfriend |A fork of the default MagicMirror² calendar module that displays multiple calendars in a weekly table view. Designed for family planning with 2–4 calendars side by side for a quick shared overview. |
|[MMM-GlassDailyCalendar](https://github.com/hearter20176/MMM-GlassDailyCalendar) |[hearter20176](https://github.com/hearter20176) |Glass-style horizontal daily calendar strip for bottom_bar. Pulls ICS feeds plus optional events from Calendar/MyAgenda and weather from MMM-AmbientWeather + weather.gov to keep a concise, day-by-day view. |
|[MMM-GoogleBirthdaysProvider](https://github.com/PalatinCoder/MMM-GoogleBirthdaysProvider) |PalatinCoder |Integrate your Google Contact's birthdays in the MagicMirror² calendar. |
|[MMM-GoogleCalendar](https://github.com/randomBrainstormer/MMM-GoogleCalendar) |randomBrainstormer |Get your Google Calendars in the shape of MagicMirror's default calendar. |
|[MMM-HAAgenda](https://github.com/FabienBounoir/MMM-HAAgenda) |[FabienBounoir](https://github.com/FabienBounoir) |Today's and tomorrow's events from every Home Assistant calendar (iCloud, Google, CalDAV…) plus a to-do list, pushed by Home Assistant: no token on the mirror. One line per event with its calendar color and a countdown. |
|[MMM-iCloud-Client](https://github.com/bitte-ein-bit/MMM-iCloud-Client) |Bitte-ein-Bit |Load iCloud addressbook and provide birthday iCal feed for calendar module and addressbook for [MMM-FRITZ-Box-Callmonitor](https://github.com/paviro/MMM-FRITZ-Box-Callmonitor). |
|[MMM-MonthlyCalendar](https://github.com/kolbyjack/MMM-MonthlyCalendar) |kolbyjack |Display your calendar events in a monthly calendar view. |
|[MMM-MyAgenda](https://github.com/hearter20176/MMM-MyAgenda) |[hearter20176](https://github.com/hearter20176) |Displays a multi-day agenda list with a liquid-glass theme, color-coded calendars, and contextual icons. It can pull events either from the core calendar module's CALENDAR_EVENTS broadcast, or fetch .ics feeds directly via its own node_helper (using [node-ical](https://www.npmjs.com/package/node-ical)). |
|[MMM-Multimonth](https://github.com/BKeyport/MMM-Multimonth) |BKeyport |Display multiple mini-calendars at the same time. |
|[MMM-MyCalendar](https://github.com/dbeltjr/MMM-MyCalendar) |dbeltjr |Same functionality as the default Calendar app but different display formatting. |
|[MMM-MyGCalendar](https://github.com/johnster000/MMM-MyGCalendar) |johnster000 |A polished month-view calendar module that connects directly to Google Calendar via iCal URL. |
|[MMM-Nextcloud-Calendar](https://github.com/ndp15/MMM-Nextcloud-Calendar) |ndp15 |A module to display, manage and edit Nextcloud calendar events. |
|[MMM-NextEvent](https://github.com/cure/MMM-NextEvent) |cure |Display a count down to the next event from [MMM-CalendarExt2](https://github.com/MagicMirrorModules/MMM-CalendarExt2). |
|[MMM-NotionCalendar](https://github.com/JHWelch/MMM-NotionCalendar) |JHWelch |Create an iCalendar feed from a Notion Database for use in the `calendar` module. |
|[MMM-TodayBlock](https://github.com/ex247/MMM-TodayBlock) |ex247 |Displays today's calendar events in a clean, minimal block. |
|[MMM-vCard2Calendar](https://github.com/n-gao/MMM-vCard2Calendar) |n-gao |Enables you to display birthdays from a contacts via a vCard. |
|[MMM-WeeksCalendar](https://github.com/arnaudsnomsed/MMM-WeeksCalendar) |arnaudsnomsed |Calendar of current month with weeks numbers. |

### Cryptocurrency

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-bitcoin](https://github.com/valmassoi/MMM-bitcoin) |valmassoi |Display bitcoin ticker price. |
|[MMM-bitcoin-portfolio](https://github.com/jeroenpeters1986/MMM-bitcoin-portfolio) |jeroenpeters1986 |Display bitcoin ticket price + worth of your own wallet/portfolio. |
|[MMM-Binance](https://github.com/brssaricicek/MMM-Binance) |brssaricicek |Display cryptocurrency information from the Binance website. |
|[MMM-CoinGecko](https://github.com/malako/MMM-CoinGecko) |malako |Display cryptocurrency information from [CoinGecko](https://www.coingecko.com/). Ticker price, logos, 7d sparkline, holdings etc. |
|[MMM-CoinMarketCap](https://github.com/glitch452/MMM-CoinMarketCap) |glitch452 |Display cryptocurrency information from the Coin Market Cap website. Ticker Price, Logos, Sparkline Graphs, etc. |
|[coinsquaremodule](https://github.com/marcomerens/coinsquaremodule) |marcomerens |Displays cryptocurreency values and trends in different currencies based of COINSQUARE. |
|[MMM-cryptocurrency](https://github.com/matteodanelli/MMM-cryptocurrency) |matteodanelli |Display cryptocurrencies ticker price, with graphs and changes over time. |
|[MMM-CryptoPortfolio](https://github.com/DzMassi/MMM-CryptoPortfolio) |DzMassi |Displays real-time performance and balance of your cryptocurrency portfolio. |
|[MMM-CryptoTicker](https://github.com/kritch83/MMM-CryptoTicker) |kritch83 |A simple horizontal or vertical scrolling cryptocurrency ticker that displays prices, 24hr change, 7day change, and vol via Kraken & other exchanges with 9 themes. |
|[MMM-ethereum](https://github.com/hansman84/MMM-ethereum) |hansman84 |Display ethereum ticker. |
|[MMM-Ethermine](https://github.com/alex-grindrod/MMM-ethermine) |alex-grindrod |Displays Ethereum miner rig statistics for miners on the ethermine.org mining pool. |
|[MMM-Gamma601](https://github.com/ASteinsdoerfer/MMM-Gamma601) |ASteinsdoerfer |Display the current status of a BitAXE OS open source bitcoin miner. |
|[MMM-LilNounsTreasury](https://github.com/XppaiCyberr/MMM-LilNounsTreasury) |XppaiCyberr |Displays the current value of the Lil Nouns Treasury. |
|[MMM-NouncilVotes](https://github.com/XppaiCyberr/MMM-NouncilVotes) |XppaiCyberr |Displays Nouncil voting participation data. |
|[MMM-NounsAuction](https://github.com/XppaiCyberr/MMM-NounsAuction) |XppaiCyberr |Displays real-time Nouns auction status. |
|[MMM-NounsTreasury](https://github.com/XppaiCyberr/MMM-NounsTreasury) |XppaiCyberr |Displays the current value of the Nouns Treasury. |
|[MMM-NounsProposal](https://github.com/XppaiCyberr/MMM-NounsProposal) |XppaiCyberr |Displays recent Nouns DAO governance proposals with voting information. |
|[MMM-NounsTimeline](https://github.com/XppaiCyberr/MMM-NounsTimeline) |XppaiCyberr |Displays a timeline of casts from Nouns Warpcast Channel. |
|[MMM-NounsStream](https://github.com/XppaiCyberr/MMM-NounsStream) |XppaiCyberr |Displays Payroll Stream from Nouns DAO. |
|[MMM-NounishReminder](https://github.com/xppaicyberr/MMM-NounishReminder) |XppaiCyberr |Displays Nounish Events. |

### Development / Core MagicMirror²

|Title |Maintainer |Description |
|:-|:-:|:-|
|[mmpm](https://github.com/Bee-Mar/mmpm) |[Bee-Mar](https://github.com/Bee-Mar) |An unofficial MagicMirror² 3rd Party Package Manager. Automates searching, installation, removal, updating, and upgrading of MagicMirror² modules. |
|[MMM-Template](https://github.com/Dennis-Rosenbaum/MMM-Template) |Dennis-Rosenbaum |A template for creating new MagicMirror² modules. |
|[MMM-AlertExt](https://github.com/MMRIZE/MMM-AlertExt) |MMRIZE |Alternative programmable alert/notification presenter. |
|[MMM-Art](https://github.com/christian-klein/MMM-Art)|christian-klein |Transforms your mirror into a digital art gallery. |
|[MMM-AutoDimmer](https://github.com/Fifteen15Studios/MMM-AutoDimmer) |[Fifteen15Studios](https://github.com/Fifteen15Studios) |Set 1 or more schedules to dim and brighten your screen at specific times. |
|[MMM-Bash](https://github.com/mathew-fleisch/MMM-Bash) |draxiom |A simple module to run a bash/terminal command on a loop, displaying stdout/stderr to screen. |
|[MMM-Buttons](https://github.com/MagicMirrorModules/MMM-Buttons) |KristjanESPERANTO |Allows you to enhance your setup by integrating physical buttons via GPIO. This module supports multiple buttons, each of which can be individually configured to perform different actions based on short or long presses. With configurable notifications and versatile functionality, MMM-Buttons provides a powerful way to interact with your MagicMirror². |
|[MMM-Carousel](https://github.com/shbatm/MMM-Carousel) |shbatm & KristjanESPERANTO |Create dynamic slideshows of your modules. Switch between different screens automatically or manually, organize modules by position, or build custom slide layouts. Great for small screens or information-rich setups. |
|[MMM-ClickToNavigate](https://github.com/Aws505/MMM-ClickToNavigate) |Aws505 |Make clickable text to navigate to different pages. |
|[MMM-connection-status](https://github.com/sheyabernstein/MMM-connection-status) |SheyaBernstein |Display internet connection status. |
|[cookiecutter-magic-mirror-module](https://github.com/xadamxk/cookiecutter-magic-mirror-module) |xadamxk |CookieCutter template for generating MagicMirror² modules. |
|[MMM-CustomElementTime](https://github.com/MMRIZE/MMM-CustomElementTime) |MMRIZE |Custom element `mm-time` launcher. |
|[MMM-Dynamic-Modules](https://github.com/gonzonia/MMM-Dynamic-Modules) |gonzonia |Change positions of modules. |
|[MMM-FF-code-injector](https://github.com/shin10/MMM-FF-code-injector) |shin10 |Multi purpose module to inject code and mess around with your mirror without developing a complete new module. |
|[MMM-Flick-Gestures](https://github.com/jancalve/MMM-flick-gestures) |jancalve |Detecting 3D gesture with GestIC Sensor (MGC3130). |
|[MMM-Forum](https://github.com/KristjanESPERANTO/MMM-Forum) |KristjanESPERANTO |Displays information from the MagicMirror² forum. Like latest posts, unread posts, etc. The module should also work for other NodeBB forums, but it is not tested. |
|[MMM-Gestures](https://github.com/thobach/MMM-Gestures) |thobach |Allows gesture control of compliments (only show when stepping in front of mirror), newsfeed (wave left / right, up for full-screen) and pages with two types of infrared sensors. Gestures can be up, down, left, right, far and close movements of the hand in front of a gesture sensor (APDS-9960) and present and away gestures in front of an IR distance sensor (GP2Y0A21YK). |
|[MMM-Gitlab-MergeRequests](https://github.com/jkschoen/MMM-Gitlab-MergeRequests) |jkschoen |Displays merge requests from gitlab and their status. |
|[MMM-GitHub-Monitor](https://github.com/fpfuetsch/MMM-GitHub-Monitor) |fpfuetsch |Displays GitHub repository information. |
|[MMM-GitHub-Notifications](https://github.com/ByteExceptionM/MMM-GitHub-Notifications) |[ByteException_](https://github.com/ByteExceptionM) |Displays clickable GitHub notifications. |
|[MMM-GPIO-HANDLER](https://github.com/Sjohn21/MMM-GPIO-HANDLER) |[Sjohn21](https://github.com/Sjohn21) |Handle GPIO, Inputs (Buttons, PIR, Other) and Outputs (including PWM), with notifications from and to other modules. |
|[MMM-GroveGestures](https://github.com/MMRIZE/MMM-GroveGestures) |MMRIZE |Detecting 3D gesture with GroveGesture Sensor(PAJ7620u2). |
|[MMM-HTMLSnippet](https://github.com/ulrichwisser/MMM-HTMLSnippet) |ulrichwisser |Include arbitrary HTML snippets in an iframe (script tags work). |
|[MMM-JokeAPI](https://github.com/Kreshnik/MMM-JokeAPI) |Kreshnik |Show jokes from the JokeAPI. |
|[MMM-LaunchBrowser](https://github.com/Aws505/MMM-LaunchBrowser) |Aws505 |Let your MagicMirror² launch a browser on top of itself. Contains control bar to return to MagicMirror². |
|[MMM-LogExt](https://github.com/MMRIZE/MMM-LogExt) |MMRIZE |Deliver the logs from frontend to backend and more features. |
|[MMM-LogfileViewer](https://github.com/schlomm/MMM-LogfileViewer) |schlomm |Monitor your system logs, application logs, or any text file with live updates and beautiful log-level color coding. |
|[MMM-Logging](https://github.com/shbatm/MMM-Logging) |shbatm & KristjanESPERANTO |Formats and displays MagicMirror's Node.js and browser console logs, with optional on-screen output. |
|[MMM-MagicMover](https://github.com/Lavve/MMM-MagicMover) |Lavve |Prevent screen burn-in on your display. |
|[MMM-Markdown](https://github.com/wilfullyapt/MMM-Markdown) |wilfullyapt |Render markdown files on your mirror. |
|[MMM-Meteosat](https://github.com/FHFH2025/MMM-Meteosat) |FHFH2025 |Display near-real-time Meteosat Third Generation (MTG) satellite imagery from the official EUMETView service. |
|[MMM-ModuleMonkeyPatch](https://github.com/MMRIZE/MMM-ModuleMonkeyPatch) |MMRIZE |On running-time monkey patch for other module. |
|[MMM-ModuleScheduler](https://github.com/ianperrin/MMM-ModuleScheduler) |ianperrin |Create schedules to control when other modules are shown, hidden or dimmed and to send notifications to other modules. |
|[MMM-ModuleToggleButton](https://github.com/balassy/MMM-ModuleToggleButton) |[balassy](https://github.com/balassy) |Shows or hides other modules when a momentary push button is pressed. Useful for development and maintenance after the module is deployed. |
|[MMM-ModuleZoom](https://github.com/st3v0rr/MMM-ModuleZoom) |[st3v0rr](https://github.com/st3v0rr) |Unhappy with your overall module alignment? Scale the MagicMirror UI globally or by screen position. |
|[MMM-Navigate](https://github.com/Ax-LED/MMM-Navigate) |AxLED |Connect a rotary encoder to MagicMirror² and use it for navigation inside of MagicMirror². |
|[MMM-NetworkConnection](https://github.com/slametps/MMM-NetworkConnection) |[Slamet PS](https://github.com/slametps) |Display network connection status (ping, download speed, upload speed). |
|[MMM-network-signal](https://github.com/PoOwAa/MMM-network-signal) |PoOwAa |Display a solid wifi logo as network signal based on ping speed. |
|[MMM-NetworkStatus](https://github.com/Ryuto-dev/MMM-NetworkStatus) |Ryuto-dev |Shows internet connectivity, ping and download/upload speeds using text and icons only, no npm dependencies; successor of the unmaintained MMM-NetworkConnection. |
|[MMM-NetworkWatch](https://github.com/TouaregWarrior/MMM-NetworkWatch/) |[TouaregWarrior](https://github.com/TouaregWarrior) |A compact network monitor. Checks run on the mirror server. |
|[MMM-NotificationSender](https://github.com/ChrisF1976/MMM-NotificationSender) |[ChrisF1976](https://github.com/ChrisF1976) |Provides a simple UI with buttons to send customizable notifications to other modules. |
|[MMM-NotificationTrigger](https://github.com/MMRIZE/MMM-NotificationTrigger) |MMRIZE |MMM-NotificationTrigger is a simple notification relay which can convert notifications from TRIGGER_NOTIFICATION to FIRE_NOTIFICATION. |
|[MMM-OnScreenMenu](https://github.com/shbatm/MMM-OnScreenMenu) |shbatm |Simple On-Screen Menu for controlling the MagicMirror². |
|[MMM-pages](https://github.com/edward-shen/MMM-pages) |edward-shen & KristjanESPERANTO |Organize modules into multiple pages to display different information, with the option to automatically rotate through these pages. |
|[MMM-pages](https://github.com/sdetweil/MMM-pages) |sdetweil |Rotate out pages of modules. This is a MMM-pages fork with a different approach of handling individual rotation times than the original project. |
|[MMM-Pages-Screencast](https://github.com/jboucly/MMM-Pages-Screencast) |[jboucly](https://github.com/jboucly) |Interface module between [MMM-pages](https://github.com/edward-shen/MMM-pages) and [MMM-Screencast](https://github.com/kevinatown/MMM-Screencast). Module to automatically change page when a video is cast on the MagicMirror². |
|[MMM-page-indicator](https://github.com/edward-shen/MMM-page-indicator) |edward-shen & KristjanESPERANTO |A helper module to display what page you're on. Intended to be used with other modules that rotate out modules. |
|[MMM-Page-Pusher](https://github.com/zerosamski/MMM-Page-Pusher) |zerosamski |Use 2 HCSR04 sensors to enable switching between pages by making a push gesture. |
|[MMM-Page-Selector](https://github.com/Veldrovive/MMM-Page-Selector) |Veldrovive |Configure location and visibity of modules on defined pages. |
|[MMM-PhoneDetect](https://github.com/PierreGode/MMM-PhoneDetect) |[Pierre Gode](https://github.com/PierreGode) |Automatically controls the screen's power based on the presence of specified phones or devices within the network. |
|[MMM-Phototvoltaik](https://github.com/ASteinsdoerfer/MMM-Photovoltaik) |[ASteinsdoerfer](https://github.com/ASteinsdoerfer) |Basic template how to open a local textfile, extract data and display on screen. |
|[MMM-ProfileSwitcher](https://github.com/BigMac1999/MMM-ProfileSwitcher) |toasti007/BigMac1999 |This module adds the ability to have different layouts for different profiles. |
|[MMM-ProfileControl](https://github.com/Tom-Hirschberger/MMM-ProfileControl) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Indicator module for MMM-ProfileSwitcher. |
|[MMM-ProxyImage](https://github.com/daxiang28/MMM-ProxyImage) |daxiang28 |Display basic auth images through a simple Express proxy. |
|[MMM-RaiderIO](https://github.com/jwcnewton/MMM-RaiderIO) |jwcnewton |Display Raider IO score for multiple characters over any realms or regions. |
|[MMM-RelativeTime-i18n](https://github.com/buxxi/MMM-RelativeTime-i18n) |buxxi |Customize all the relative times in the default module (and others) that depend on moment.js |
|[MMM-Remote-Control](https://github.com/Jopyth/MMM-Remote-Control) |Jopyth & KristjanESPERANTO |Cleanly shutdown or reboot your mirror, install and configure modules, and turn your monitor on and off from a simple web page, i.e. from your smartphone. |
|[MM-Remote](https://github.com/Klettner/MM-Remote) |[Klettner](https://github.com/Klettner) |Android 📱 and Windows-desktop 💻 app to control your MagicMirror² remotely. (Shutdown, reboot, toggle monitor on/off, change brightness of monitor, custom-commands, etc.). |
|[MMM-Scenes2](https://github.com/MMRIZE/MMM-Scenes2) |MMRIZE |Change screen scenes by time and order with animation effect. |
|[MMM-SendNotificationButton](https://github.com/ralberth/MMM-SendNotificationButton) |ralberth |Web form to send arbitrary messages via `this.sendNotification()`. |
|[MMM-SmartTouch](https://github.com/EbenKouao/MMM-SmartTouch) |[EbenKouao](https://github.com/EbenKouao) |This module allows you to transform your MagicMirror² into a touchscreen interactive experience. This includes hiding all modules (Standby Mode) and Side Menu Option to shutdown your mirror via MagicMirror² UI. |
|[MMM-SocketClientController](https://github.com/totoluto/MMM-SocketClientController) |[totoluto](https://github.com/totoluto/) |This module allows you to control your MagicMirror² via an external API. It listens to the socket events which are deployed by your socket server. |
|[MMM-Tabulator](https://github.com/E3V3A/MMM-Tabulator) |[E:V:A](https://github.com/E3V3A) |A Demo module for using [Tabulator](https://tabulator.info) to directly parse JSON/XML into MM DHTML tables. |
|[MMM-ViewNotifications](https://github.com/glitch452/MMM-ViewNotifications) |glitch452|Display a list of notifications that have been broadcast to all the modules. |

### Education

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-AtomVisualizer](https://github.com/KristjanESPERANTO/MMM-AtomVisualizer) |KristjanESPERANTO |Displays an animated atom in a Bohr-style model. |
|[MMM-BirdNET](https://github.com/BrianHepler/MMM-BirdNET) |[Brian Hepler](https://github.com/BrianHepler) |Display submissions to BirdNET, Cornell University's machine learning project to identify birds by their song. |
|[MMM-Canvas](https://github.com/dbeltjr/MMM-Canvas) |[Dale Belt](https://github.com/dbeltjr) |Display upcoming assignments from Canvas LMS platform. Fork from chase-cromwell/MMM-Canvas (no longer active). |
|[MMM-CanvasCalendar](https://github.com/dbeltjr/MMM-CanvasCalendar) |[Dale Belt](https://github.com/dbeltjr) |Displays upcoming assignments from the Canvas LMS via the built-in iCal calendar feed. No API token is required. |
|[MMM-ChaosTheory](https://github.com/charleswest775/MMM-ChaosTheory) |[Charles West](https://github.com/charleswest775) |Chaos theory in motion: the Lorenz attractor, diverging double pendulums, fractal basins, the three-body problem and more, physically correct, with their equations and live numbers. |
|[MMM-ChaoticBilliards](https://github.com/charleswest775/MMM-ChaoticBilliards) |[Charles West](https://github.com/charleswest775) |Chaotic billiards: balls leaving one point 10⁻⁶ rad apart stay together in an ellipse and part in Bunimovich's stadium, drawn as a long exposure. |
|[MMM-Chladni](https://github.com/charleswest775/MMM-Chladni) |[Charles West](https://github.com/charleswest775) |Chladni figures: sand on a vibrating plate settles on its nodal lines; 49 modes, with the note a steel plate would sound. |
|[MMM-DoublePendulum](https://github.com/charleswest775/MMM-DoublePendulum) |[Charles West](https://github.com/charleswest775) |Sensitive dependence: five double pendulums released 10⁻⁶ rad apart swing as one, then fan out, with a log plot of their spread. |
|[MMM-duolingo-streak](https://github.com/thomaspich/MMM-duolingo-streak) |[thomaspich](https://github.com/thomaspich) |Display current Duolingo streak. |
|[MMM-eswordoftheday](https://github.com/daniel-windsor/MMM-eswordoftheday) |[Dan Windsor](https://github.com/daniel-windsor) |Display a Spanish word of the day along with translations and example sentences. |
|[MMM-Facts](https://github.com/alanshen111/MMM-Facts) |[Alan Shen](https://github.com/alanshen111) |Displays some interesting facts! Makes your mirror look like an RPG loading screen. |
|[MMM-FF-cht-sh](https://github.com/shin10/MMM-FF-cht-sh) |shin10 |Display random or your most treasured [cheat sheets](https://cht.sh) and learn something new while you have your cup of coffee. |
|[MMM-FractalBasins](https://github.com/charleswest775/MMM-FractalBasins) |[Charles West](https://github.com/charleswest775) |A pendulum over three magnets: each pixel coloured by the magnet it ends over, then a zoom into the fractal boundary between them. |
|[MMM-FractalZoom](https://github.com/charleswest775/MMM-FractalZoom) |[Charles West](https://github.com/charleswest775) |An infinite zoom into the Mandelbrot set and Julia sets, down to 10¹⁰×, rendered in web workers. |
|[MMM-Hanzi](https://github.com/tderflinger/MMM-Hanzi) |TD |Learn Chinese Hanzi characters directly on your MagicMirror². This module rotates between a configurable number of characters. |
|[MMM-History](https://github.com/cowboysdude/MMM-History) |Cowboysdude |Displays History that happened on today's date. |
|[MMM-LibraryMonitor](https://github.com/HeikoGr/MMM-LibraryMonitor) |HeikoGr |Shows which media are currently borrowed from the local library (via OPAC account) and when they are due. |
|[MMM-LogisticMap](https://github.com/charleswest775/MMM-LogisticMap) |[Charles West](https://github.com/charleswest775) |The road to chaos: the logistic map's bifurcation diagram paints itself, then a cobweb sweeps through period doubling into chaos. |
|[MMM-LorenzAttractor](https://github.com/charleswest775/MMM-LorenzAttractor) |[Charles West](https://github.com/charleswest775) |The Lorenz attractor: three trajectories released 10⁻⁵ apart trace the butterfly as one, then split, while the view turns in 3D. |
|[MMM-MCHF-Astra](https://github.com/FoggEyez/MMM-MCHF-Astra) |[FoggEyez](https://github.com/FoggEyez) |Offline star canopy with local astronomy and optional constellation lines. Public preview. |
|[MMM-NightSky](https://github.com/charleswest775/MMM-NightSky) |[Charles West](https://github.com/charleswest775) |Tonight's sky over your mirror as a star chart: constellations, planets, the Moon in its phase, risings, and one star's story. |
|[MMM-Planetarium](https://github.com/MMRIZE/MMM-Planetarium) |MMRIZE |Make your mirror to a Planetarium. |
|[MMM-phase6](https://github.com/ms-zone-41/MMM-phase6) |[ms-zone-41](https://github.com/ms-zone-41) |Display [phase6](https://www.phase-6.de/) vocabulary learning statistics (last learned, due count, learning streak) for one or more family profiles. |
|[MMM-PL_WOTD](https://github.com/mjb527/MMM-PL_WOTD) |mjb527 |Displays a Polish word of the day with examples and the English translations. |
|[MMM-PlanetsDance](https://github.com/charleswest775/MMM-PlanetsDance) |[Charles West](https://github.com/charleswest775) |Real orbits from today drawn as figures: Venus's five-petalled rose, the planets' loops, Jupiter and Saturn's great conjunctions. |
|[MMM-Rehearsal](https://github.com/bwente/MMM-Rehearsal) |[bwente](https://github.com/bwente) |A phone-controlled teleprompter for rehearsing speeches on your mirror, with voice tracking, automatic pacing, and private local scoring. |
|[MMM-Rule30](https://github.com/charleswest775/MMM-Rule30) |[Charles West](https://github.com/charleswest775) |Rule 30: one rule, drawn a row at a time from a single cell: regular on the left, random on the right. |
|[MMM-SacredGeometry](https://github.com/charleswest775/MMM-SacredGeometry) |[Charles West](https://github.com/charleswest775) |A new sacred geometry figure each time (Flower of Life, Metatron's Cube, star polygons…), drawn with compass and straightedge from the centre out. |
|[MMM-SchoolWeek](https://github.com/ago1776/MMM-SchoolWeek) |ago1776 |Weekly school timetable — active day shown in full (colour blocks, times, breaks as gaps), other days compact. Configurable subjects/days/locale. |
|[MMM-Skola24](https://github.com/retroflex/MMM-Skola24) |retroflex |Shows this week's school timetable from the Swedish school system Skola24. |
|[MMM-SnowCrystal](https://github.com/charleswest775/MMM-SnowCrystal) |[Charles West](https://github.com/charleswest775) |A snow crystal grown live in Reiter's model, never the same twice, with the stories of Kepler, Bentley and Nakaya. |
|[MMM-Stundenplan](https://github.com/AJOCHAM/MMM-Stundenplan) |AJocham |Displays a simple timetable. Configuration exclusively via config.js. Supports iCal holiday calendars, multiple children, colors, times, and rooms. |
|[MMM-SymmetricIcons](https://github.com/charleswest775/MMM-SymmetricIcons) |[Charles West](https://github.com/charleswest775) |Symmetry in chaos: one point hopping chaotically, millions of times, develops a symmetric picture (after Field & Golubitsky). |
|[MMM-ThreeBody](https://github.com/charleswest775/MMM-ThreeBody) |[Charles West](https://github.com/charleswest775) |The three-body problem as a long exposure: Burrau's Pythagorean problem, Lagrange's triangle and the figure-eight, each with a ghost 10⁻⁶ away. |
|[MMM-Tilings](https://github.com/charleswest775/MMM-Tilings) |[Charles West](https://github.com/charleswest775) |Tilings that never repeat, laid tile by tile: Penrose, Ammann–Beenker, hyperbolic Circle Limits, and the hat. |
|[MMM-Webuntis](https://github.com/HeikoGr/MMM-Webuntis) |HeikoGr |It allows you to display your kids' canceled and irregular lessons for schools using [Untis](https://www.untis.at) software to organize school's timetables. |
|[MMM-Whoop](https://github.com/frankrenehan/MMM-Whoop) |frankrenehan |This module allows you to show your basic Whoop data with a comparison to the prior day along with today's activity. Multi-user support included.|
|[MMM-WordGenius](https://github.com/drventure/MMM-WordGenius) |drventure |Displays the WordGenius.com word of the day along with its part of speech, pronunciation, definition, and occasionally, its origin. |
|[MMM-WordOfTheDay](https://github.com/jmwyds/MMM-WordOfTheDay) |jmwyds |Displays the Merriam-Webster word of the day along with its part of speech, pronunciation, definition, and an example. |
|[MMM-wordnik](https://github.com/SVendittelli/MMM-wordnik) |Vendittelli |Get the word of the day, its definition, and origin. |
|[MMM-WOTD](https://github.com/mumblebaj/MMM-WOTD) |mumblebaj |Yet another word of the day module. The special feature is that you can select multiple languages and it will display as a carousel. |

### Entertainment / Misc

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-1-Second-A-Day](https://github.com/GaryLChew/MMM-1-Second-A-Day) |[GaryLChew](https://github.com/GaryLChew) and [Kyle-Stadelmann](https://github.com/Kyle-Stadelmann) |Record daily 1-second-clips and automatically generate a 1-second-a-day video of your life. |
|[MM-Adventskalender](https://github.com/ChrisF1976/MMM-Adventskalender) |ChrisF1976 |Simple advent calendar. New in 2024. Will be updated in 2025. |
|[MMM-AmLich](https://github.com/diyeverythingvn/MMM-AmLich) |CuongNV |Am Lich - Lunar Date - Vietnamese Language. |
|[MMM-AoC](https://github.com/JonasTriki/MMM-AoC) |[JonasTriki](https://github.com/JonasTriki) |Displays a private leaderboard in Advent of Code. |
|[MMM-ApexLegends](https://github.com/retroflex/MMM-ApexLegends) |retroflex |Shows stats (level, kills and global rank) for players of Apex Legends. |
|[MMM-APOD](https://github.com/grenagit/MMM-APOD) |Grena |Display the last Astronomy Picture Of the Day (APOD). This is an evolution of MMM-nasaastropic. Supports image and video and display title, description and copyright. |
|[MMM-ArtReference](https://github.com/Hkattelu/MMM-ArtReference) |Hkattelu |Displays drawing reference images and lets you manage them from a phone. Supports batch uploads, thumbnail and swipe navigation, grayscale, flipping, a thirds grid, and adjustable posterization. |
|[MMM-AsteroidWatch](https://github.com/TouaregWarrior/MMM-AsteroidWatch/) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays upcoming near-Earth asteroid encounters using NASA/JPL close-approach data. No API key required. |
|[MMM-Astrology](https://github.com/cowboysdude/MMM-Astrology) |Cowboysdude |Displays daily, weekly or monthly horoscopes. |
|[MMM-AvfallshentingOslo](https://github.com/blixhavn/MMM-AvfallshentingOslo) |Blixhavn |Show the next waste pickup dates for any address in Oslo, Norway. |
|[MMM-BackgroundSlideshow](https://github.com/darickc/MMM-BackgroundSlideshow) |darickc |Show fullscreen slideshow in background from images in a local folder. Great for a photo frame. |
|[MMM-bernwordclock](https://github.com/splattner/MMM-bernwordclock) |splattner |Displays a Word Clock written in the Swiss German dialect of Bern. |
|[MMM-BinaryClock](https://github.com/nikobix/MMM-BinaryClock) |Nikobix |Simple Binary Clock. |
|[MMM-BirdOfTheDay](https://github.com/cgillinger/MMM-BirdOfTheDay) |cgillinger |Displays a new bird every day with a photo, name, and interesting facts. Powered by the Nuthatch API by Last Elm Software, it's perfect for bird enthusiasts or anyone who wants to bring a touch of nature to their MagicMirror setup. |
|[MMM-Birthdays](https://github.com/jms3700/MMM-Birthdays) |jms3700 |Show a table of upcoming birthdays for a list of people you provided. Nice not to forget birthdays. |
|[MMM-birthdays](https://github.com/amitchone/MMM-birthdays) |[amitchone](https://github.com/amitchone) |A simple, lightweight birthday reminder - specified either via simple JSON file or in `config.js`. Supports multiple languages. |
|[MMM-BlaguesAPI](https://github.com/pcurt/MMM-BlaguesAPI) |[pcurt](https://github.com/pcurt) |Show french jokes from the BlaguesAPI <https://www.blagues-api.fr>. |
|[MMM-BrawlStars](https://github.com/retroflex/MMM-BrawlStars) |retroflex |Shows stats (level, trophies and victories) for players of mobile game Brawl Stars. |
|[MMM-Brewdog](https://github.com/jsteel715/MMM-Brewdog) |jsteel715 |Displays information about beers available from Brewdog. |
|[MMM-Bob-Ross](https://github.com/Veldrovive/MMM-Bob-Ross) |Veldrovive |Spice up your life with a happy little painting and video of the man himself. |
|[MMM-BoredDaily](https://github.com/CptMeetKat/MMM-BoredDaily) |[CptMeetKat](https://github.com/CptMeetKat) |Display ideas for when you're bored to keep your boring life fresh. |
|[MMM-CalvinAndHobbes](https://github.com/rahultadak/MMM-CalvinAndHobbes) |rahultadak |Displays the daily Calvin and Hobbes comic. |
|[MMM-Canteen](https://github.com/KristjanESPERANTO/MMM-Canteen) |KristjanESPERANTO |Show meals from canteens (Germany and Switzerland). |
|[MMM-CECControl](https://github.com/nischi/MMM-CECControl) |Nischi |Send Notification to this module to turn TV over HDMI on or off. |
|[MMM-Chance](https://github.com/ryan-d-williams/MMM-Chance) |[ryan-d-williams](https://github.com/ryan-d-williams) |Perform random chance actions (coin flips and dice rolls) - with animations! |
|[MMM-Charms](https://github.com/testingonlypi/MMM-Charms) |[testingonlypi](https://github.com/testingonlypi) |Displays rotating quote, affirmation, family prompt, reminder, or themed charm packs, with local/remote packs, timed sets, and optional on-screen controls. |
|[MMM-Chuck-Norris](https://github.com/toddsantoro/MMM-Chuck-Norris) |[Todd Santoro](https://toddsantoro.com) |Displays a random Chuck Norris fact using a free public API. |
|[MMM-Cinestar-FDW](https://github.com/LukasWestholt/MMM-Cinestar-FDW) |LukasWestholt |Displays "Film der Woche" of Cinestar cinemas in Germany. |
|[MMM-CivitAI](https://github.com/Andoramb/MMM-CivitAI) |andoramb |Display AI generated images from CivitAI. |
|[MMM-Clash-Royale](https://github.com/ianperrin/MMM-Clash-Royale) |ian |Display random Clash Royale decks. |
|[MMM-ClashRoyaleChests](https://github.com/chicohernando/MMM-ClashRoyaleChests) |[chicohernando](https://github.com/chicohernando) |This will show you your upcoming chests to open in ClashRoyale. |
|[MMM-Clockinese](https://github.com/mykle1/MMM-Clockinese) |Mykle1 |A simple analog clock module using Chinese numbers. |
|[MMM-CloneWarsQuotes](https://github.com/macd2point0/MMM-CloneWarsQuotes) |macd2point0 |Display a random intro quote from *The Clone Wars* television series, seasons 1-6. |
|[MMM-Comic](https://github.com/cowboysdude/MMM-Comic) |Cowboysdude |Calvin and Hobbes and Frazz comic strip. |
|[MM-concert-calendar](https://github.com/muilpp/MM-concert-calendar) |[muilpp](https://github.com/muilpp) |Shows concerts around you of the bands you listen to the most. |
|[MMM-Confucius-say](https://github.com/jttaylor/MMM-Confucius-say) |[jttaylor](https://github.com/jttaylor) |Displays some funny Confucius say quotes. |
|[MMM-Cookidoo](https://github.com/ChrisF1976/MMM-Cookidoo) |[ChrisF1976](https://github.com/ChrisF1976) |Displays recipes for the Thermomix. |
|[MMM-CountUP](https://github.com/bibaldo/MMM-CountUP) |bibaldo |Shows a progressive counter from a specific date. |
|[MMM-CoupleDays](https://github.com/wiesty/MMM-CoupleDays) |[wiesty](https://github.com/wiesty) |Display the number of days, weeks, months, and years since a specified date, serving as a romantic reminder for couples 💌. Can also be used for Birthdays 📆. |
|[MMM-Cronixie](https://github.com/timophey/MMM-Cronixie) |[timophey](https://github.com/timophey) |Virtual model of physical Cronixie (Led Nixie) clock. |
|[MMM-CrumblCOTW](https://github.com/dcwestra/MMM-CrumblCOTW) |[dcwestra](https://github.com/dcwestra) |Displays the current Cookies of the Week for Crumble Cookies. |
|[MMM-CulversFOTD](https://github.com/dcwestra/MMM-CulversFOTD) |[dcwestra](https://github.com/dcwestra) |Displays the current Flavor of the Day from your local Culver's restaurant. |
|[MMM-CyanideHappiness](https://github.com/werthdavid/MMM-CyanideHappiness) |werthdavid |Displays the daily Cyanide&Happiness Comic. |
|[MMM-Dad-Jokes](https://github.com/brucetony/MMM-Dad-Jokes) |brucetony |Simple display of dad jokes from icanhazdadjoke.com. |
|[MMM-DadJoke](https://github.com/bderickson/MMM-DadJoke) |bderickson |Shows a dad joke from GroanDeck every hour. Optional max length keeps it on one line. |
|[MMM-DailyACVillager](https://github.com/Nickiroo/MMM-DailyACVillager) |[Nickiroo](https://github.com/Nickiroo) |Displays a random AC villager with a picture and some traits. Inspired by MMM-DailyPokemon. |
|[MMM-DailyDilbert](https://github.com/andrecarlucci/MMM-DailyDilbert) |andrecarlucci |Displays the daily Dilbert strip. |
|[MMM-DailyPokemon](https://github.com/NolanKingdon/MMM-DailyPokemon) |NolanKingdon |Displays a random Pokemon, it's type, and stats daily. |
|[DailyXKCD](https://github.com/Blastitt/DailyXKCD) |Blastitt |Displays the daily XKCD web comic. |
|[MMM-DateOnly](https://github.com/grabenhenrich/MMM-DateOnly) |grabenhenrich |Shows the date without a clock (if you have one in another place). |
|[MMM-DeepSpaceNetwork](https://github.com/TouaregWarrior/MMM-DeepSpaceNetwork/)|[TouaregWarrior](https://github.com/TouaregWarrior)|Monitor reported spacecraft communications across the Deep Space Network in near real time, from lunar orbiters to distant interstellar explorers. |
|[MMM-DigClock](https://github.com/justjim1220/MMM-DigClock) |justjim1220 |modified defult clock showing only the digital part. |
|[MMM-DigitalAlarmClock](https://github.com/justjim1220/MMM-DigitalAlarmClock) |justjim1220 |A vintage-style Digital Alarm Clock integrating MMM-DigClock and MMM-AlarmClock. |
|[mmm-dropbox](https://github.com/michael5r/mmm-dropbox) |michael5r |Takes images from a Dropbox folder, scales & formats them nicely, and then displays them in organized rows. |
|[MMM-DropboxPictures](https://github.com/MMRIZE/MMM-DropboxPictures) |MMRIZE |Presenting Pictures from Dropbox (Successor of MMM-DropboxWallpaper). |
|[MMM-EasyPix](https://github.com/KristjanESPERANTO/MMM-EasyPix) |KristjanESPERANTO |The easiest way to show pictures on your mirror. |
|[MMM-EventHorizon](https://github.com/mykle1/MMM-EventHorizon) |Mykle1 |Simple countdown timer for events. Birthdays, weddings, anniversaries, vacations, etc. |
|[MMM-EveryNews](https://github.com/themox/MMM-EveryNews) |[themox](https://github.com/themox) |Over 30,000 News sources! Up to 10 at once. Simplified addition to your config entry. |
|[MMM-EventSearch](https://github.com/ChrisF1976/MMM-EventSearch) |ChrisF1976 |Fetches and displays event information using the SerpAPI to search for events based on a given query. |
|[MMM-EyeCandy](https://github.com/mykle1/MMM-EyeCandy) |Mykle1 |Add some EyeCandy to your mirror. You can even choose your own local images or internet images. |
|[MMM-Face-Gesture](https://github.com/Michdo93/MMM-Face-Gesture) |[Michdo93](https://github.com/Michdo93) |Face recognition and hand gestures (swipe, open hand, fist, thumbs up) with one camera – OpenCV only (YuNet, SFace, MediaPipe hand models), no dlib, no cloud, Pi or USB camera; profiles via classes or MMM-ProfileSwitcher. Modernized successor of MMM-Face-Reco-DNN. |
|[MMM-Face-Reco-DNN](https://github.com/nischi/MMM-Face-Reco-DNN) |Nischi |All new version of Face Recognition with Open CV 4.1 and Deep Neural Network. |
|[MMM-Faces](https://github.com/njwilliams/MMM-Faces) |njwilliams |Yet Another Facial Recognition system, with admin tooling to make all the AI/ML easy to maintain and supporting hardware acceleration. |
|[MMM-Face-Recognition-SMAI](https://github.com/EbenKouao/MMM-Face-Recognition-SMAI) |[EbenKouao](https://github.com/EbenKouao) |This module allows you to access profiles using face recognition. This works on the back of OpenCV face recognition module. Program this script to control applicances e.g. Smart Plugs, or lights based on an individual's face profile being recognized. |
|[MMM-Facial-Recognition](https://github.com/JonasGoebel/MMM-Facial-Recognition) |PaViRo |Facial recognition and module swapping based on the current user. |
|[MMM-FF-digital-rain](https://github.com/shin10/MMM-FF-digital-rain) |shin10 |Wake up, $USER... A module giving you the cyberpunk feeling in the morning that you deserve. The Matrix has you... |
|[MMM-FF-Evan-Roth-Red-Lines](https://github.com/shin10/MMM-FF-Evan-Roth-Red-Lines) |shin10 |Display Evan Roth's artwork "Red Lines" (2018) and participate in it's p2p ring. If you wonder what it is or why it's important, head to [www.redlines.network](https://www.redlines.network) or check out installations and talks on [youtube](https://www.youtube.com/results?search_query=evan+roth+red+lines). |
|[MMM-FF-Genius-Lyrics](https://github.com/shin10/MMM-FF-Genius-Lyrics) |shin10 |This module complements the [MMM-Spotify module](https://github.com/skuethe/MMM-Spotify) and listens for it's song info notifications to automatically fetch the lyrics for the currently playing song. API key required. |
|[MMM-FF-tenor-gif](https://github.com/shin10/MMM-FF-tenor-gif) |shin10 |Display random gifs by topic from [tenor](https://tenor.com). API key required. |
|[MMM-FF-XKCD](https://github.com/shin10/MMM-FF-XKCD) |shin10 |Show latest, random or your favourite [XKCD](https://xkcd.com) comic. Navigate by events and read on where you left yesterday. |
|[MMM-Fireworks](https://github.com/ChrisF1976/MMM-Fireworks) |ChrisF1976 |Shows a firework animation on your Mirror. |
|[MMM-Fish](https://github.com/nigel-daniels/MMM-Fish) |[nigel-daniels](https://github.com/nigel-daniels) |Shows a fish every day, fish is good for you :) |
|[MMM-Flickr](https://github.com/kapsolas/MMM-Flickr) |kapsolas |Load last 20 images posted to user's Flickr photostream to mirror and animate them. API key required. |
|[MMM-FlipClock](https://github.com/MarcLandis/MMM-FlipClock) |MarcLandis |A classic flip clock that is powered by the awesome [flip plugin](https://pqina.nl/flip). |
|[MMM-fortnite-stats](https://github.com/sebastian-ch/MMM-fortnite-stats) |[sebastian-ch](https://github.com/sebastian-ch) |Display Fortnite Stats. |
|[MMM-Fortnite](https://github.com/retroflex/MMM-Fortnite) |retroflex |Shows Fortnite players' stats (score, matches played and kills). |
|[MMM-FSAPI](https://github.com/MarcLandis/MMM-FSAPI) |MarcLandis |Show what is playing on your Frontier Silicon powered radio. |
|[MMM-FunnyHolidays](https://github.com/mattileh/MMM-FunnyHolidays) |Mattileh |Shows Today's and Tomorrow's "funny" holidays around world (datasource <www.webcal.fi>). |
|[MMM-GameOfLife](https://github.com/raywo/MMM-GameOfLife) |raywo |Displays a grid simulating the [Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life). |
|[MMM-germanwordclock](https://github.com/princemaxwell/MMM-germanwordclock) |princemaxwell |Displays a Word Clock written in German. |
|[MMM-GIFDisplayer](https://github.com/calicopizzadelivery/MMM-GIFDisplayer) |[calicopizzadelivery](https://github.com/calicopizzadelivery) |Display a single GIF (animated, transparent-background friendly) at a fixed size and position on your mirror. |
|[MMM-GlassClock](https://github.com/hearter20176/MMM-GlassClock) |[hearter20176](https://github.com/hearter20176) |Displays a liquid glass clock. |
|[MMM-Globe](https://github.com/Eunanibus/MMM-Globe) |Eunanibus |Displays a rotating globe constructed of Hexadecimal shapes specifically formatted to look great on a MagicMirror. |
|[MMM-Globe](https://github.com/rkorell/MMM-Globe) |[Dr. Ralf Korell](https://github.com/rkorell/) |Displays live image of our planet. |
|[MMM-GoogleCast](https://github.com/ferferga/MMM-GoogleCast) |ferferga |See what's playing in your Google Cast device. |
|[MMM-GoogleDriveSlideShow](https://github.com/clegallic/MMM-GoogleDriveSlideShow) |clegallic |Slideshow of photos stored in Google Drive. |
|[MMM-GooglePhotos](https://github.com/hermanho/MMM-GooglePhotos) |[hermanho](https://github.com/hermanho) |Image gallery or wallpaper with your Google Photos account. |
|[MMM-GooglePhotosPicker](https://github.com/Justin-Shultz/MMM-GooglePhotosPicker) |Justin-Shultz |Full-screen slideshow of photos you pick in Google Photos, cached on the mirror. Uses Google's Picker API, so it still works after the 2025 Google Photos API changes. |
|[MMM-Halloween](https://github.com/SLFaleiro/MMM-Halloween) |[SLFaleiro](https://github.com/SLFaleiro) |🎃 Adds a spooky Halloween theme to your display by animating ghosts across the screen. |
|[MMM-HappyHours](https://github.com/aleckeller/MMM-HappyHours) |aleckeller |Find and display local happy hours. |
|[MMM-HolidayLights](https://github.com/justjim1220/MMM-HolidayLights) |justjim1220 |Modified from cowboydude's MMM-Xmas for different holidays, events, et.al. |
|[MMM-horoscope](https://github.com/morozgrafix/MMM-horoscope) |MMM-horoscope |Displays Daily Horoscope. |
|[MMM-HumanCalendar](https://github.com/mykle1/MMM-HumanCalendar) |Mykle1 |A different kind of calendar. |
|[MMM-HumanClock](https://github.com/mykle1/MMM-HumanClock) |Mykle1 |A different kind of clock. |
|[MMM-Insults](https://github.com/mykle1/MMM-Insults) |Mykle1 |Alternative to the compliments module. |
|[MMM-IronManGIF](https://github.com/2hdlockness/MMM-IronManGIF) |[2hdlockness](https://github.com/2hdlockness) |Nice gifs on the theme of "IronMan". |
|[MMM-ISS](https://github.com/daterrell/MMM-ISS) |daterrell |Display International Space Station fly-overs in your area. |
|[MMM-ISS-Map](https://gitlab.com/khassel/MMM-ISS-Map) |[karsten13](https://gitlab.com/karsten13) |Displays current position of the International Space Station on a map. |
|[MMM-ISS-Live](https://github.com/KristjanESPERANTO/MMM-ISS-Live) |KristjanESPERANTO |Displays live video from the International Space Station. |
|[MMM-ITCH-IO](https://github.com/Xanthus1/MMM-ITCH-IO) |Xanthus1 |Displays recently featured and highly rated free games from <https://itch.io>. |
|[MMM-ImageFileWatcher](https://github.com/basknol/MMM-ImageFileWatcher) |basknol |Displays an image for a period of time when added/uploaded to a directory. |
|[MMM-ImageSlideshow](https://github.com/mihanich/MMM-ImageSlideshow) |mihanich |Displays images one-at-a-time from local folders. |
|[MMM-ImagesPhotos](https://github.com/sdetweil/MMM-ImagesPhotos) |sdetweil |Show images and photos. |
|[MMM-ImmichSlideShow](https://github.com/pelaxa/MMM-ImmichSlideShow) |pelaxa |Display images fullscreen, one at a time on a fixed interval, from [Immich](https://immich.app/). |
|[MMM-ImmichTileSlideShow](https://github.com/enarciso/MMM-ImmichTileSlideShow) |enarciso |Fullscreen, tile‑based [Immich](https://immich.app/) slideshow (mosaic) with internal proxy, captions, featured center tiles, and periodic reshuffle. |
|[MMM-Inspirobot](https://github.com/JonathanAndersonPE/MMM-inspirobot) |JonathanAndersonPE-GitHub |Displays AI generated inspirational images from Inspirobot.me. |
|[MMM-Instagram2020](https://github.com/AlexanderSalter/MMM-Instagram2020) |[AlexanderSalter](https://github.com/AlexanderSalter) |Display your Instagram photos and comments. It makes use of the new Facebook Instagram Graph API. |
|[MMM-InstagramView](https://gitlab.com/doctorfree/MMM-InstagramView) |doctorfree |Display your Instagram photos, videos, multiple media postings, and post description. Makes use of the Facebook Instagram Graph API. |
|[MMM-Jellyfin](https://github.com/meni555/MMM-Jellyfin) |meni555 |Shows the latest movies and series of a Jellyfin server. |
|[MMM-JellyfinNowPlaying](https://github.com/zanix/MMM-JellyfinNowPlaying) |[zanix](https://github.com/zanix) |Shows what is currently playing on your [Jellyfin](https://jellyfin.org) server. |
|[MMM-JEOPARDY-Enhanced](https://github.com/fering3/MMM-JEOPARDY-Enhanced) |fering3 |Discover a treasure trove of over 156,800 meticulously crafted clues and answers from the show, ensuring endless entertainment and excitement. |
|[MMM-JewishDate](https://github.com/yohaybn/MMM-JewishDate) |yohaybn |Displays the current Jewish date. |
|[MMM-Jokes](https://github.com/n00b42/MMM-Jokes) |n00b42 |Load random jokes from the web (Fork of outdated aegis1980 MMM-jokes). |
|[MMM-JukeBox](https://github.com/gitgitaway/MMM-JukeBox) |[gitgitaway](https://.github.com/gitgitaway) |JukeBox faceplate that automaticaly populates with buttons that lets you play your music from the SD card, USB or URL, can be set to auto shuffel play and will continue playing even when module hidden. |
|[MMM-Kanji-Random](https://github.com/njwilliams/MMM-Kanji-Random) |njwilliams |Show a random Kanji. |
|[MMM-KudaGo](https://github.com/polarbearjngl/MMM-KudaGo) |polarbearjngl |Can show upcoming events (concerts, theater plays, exhibitions and etc.), that collected from [KudaGo](https://kudago.com). |
|[MMM-kudos](https://github.com/thomo/MMM-kudos) |thomo |Compliment clone - allows to define when (at which hour) the used kudo(compliment) subset will change and you can define further subsets - up to one for each hour. |
|[MMM-Lastfm](https://github.com/RineshRamadhin/MMM-Lastfm) |RineshRamadhin |Displays the Last.fm scrobble currently playing. Supports Spotify, YouTube, Tidal, SoundCloud, MixCloud and [many others](https://www.last.fm/about/trackmymusic). |
|[MMM-learnlanguage](https://github.com/thekampany/MMM-learnlanguage) |theKampany |Learn a (new foreign language) word every time you look in the mirror. |
|[MMM-Letterboxd](https://github.com/tristanburke/MMM-Letterboxd) |tristanburke |Display recent Letterbox reviews from a list of users. |
|[MMM-lichess-daily](https://github.com/tonymorris-MM/MMM-lichess-daily) |tonymorris-MM |The lichess.org daily puzzle. |
|[MMM-lichess-tv-live](https://github.com/andyklimczak/MMM-lichess-tv-live) |[andyklimczak](https://github.com/andyklimczak) |Watch the top live games on lichess. |
|[MMM-LiteraryClock](https://github.com/bwente/MMM-LiteraryClock) |[bwente](https://github.com/bwente) |Displays a literary passage that mentions the current time, with the time phrase emphasized. |
|[MMM-LiveLyrics](https://github.com/Fabrizz/MMM-LiveLyrics) |[Fabrizz](https://github.com/Fabrizz) |Show the lyrics of your current Spotify track. Connects to [MMM-OnSpotify](https://github.com/Fabrizz/MMM-OnSpotify), customizable everything! |
|[MMM-LocalEvents](https://github.com/dwoolridge/MMM-LocalEvents) |dwoolridge |Upcoming events in your city from G**gle. Could be an update to the "Eventful API". Modular so additional event providers can be added. |
|[MMM-LOTR-Quotes](https://github.com/jaylingelbach/MMM-LOTR-Quotes) |[Jay Lingelbach](https://github.com/jaylingelbach) |Displays random Lord of the rings quotes. |
|[MMM-LunarDate](https://github.com/MMRIZE/MMM-LunarDate) |MMRIZE |Displays the lunar date of today (Chinese Zodiac). |
|[MMM-LunchMenu](https://github.com/mjryan253/mmm-lunchmenu) |[MJRyan253](https://github.com/mjryan253) |Display school lunch menus. Default is once-a-day scrape, and serve of the daily information. Use it to collect info off any site and display in MagicMirror². |
|[MMM-MagicSuperHero](https://github.com/Lavve/MMM-MagicSuperHero) |Lavve |Shows super heroes on your mirror. |
|[MMM-MarineTraffic](https://github.com/owenfromcanada/MMM-MarineTraffic) |[OwenFromCanada](https://owenfromcanada.com) |Displays marine traffic for a customized area. |
|[MMM-MatrixRain](https://github.com/syntosys-101/MMM-MatrixRain) |syntosys-101 |Displays a fullscreen Matrix-style digital rain animation as a background layer behind all your other modules. |
|[MMM-MCHF-Echo](https://github.com/FoggEyez/MMM-MCHF-Echo) |[FoggEyez](https://github.com/FoggEyez) |Responsive Spotify display with intact artwork, ambient glow and stale-data fades; existing OnSpotify or independent setup. Public preview. |
|[MMM-MCHF-Hora](https://github.com/FoggEyez/MMM-MCHF-Hora) |[FoggEyez](https://github.com/FoggEyez) |Offline observatory clock with adaptive dial faces, Gothic Flip digits and optional locally calculated daylight. Public preview. |
|[MMM-MCHF-Rite](https://github.com/FoggEyez/MMM-MCHF-Rite) |[FoggEyez](https://github.com/FoggEyez) |Customizable holiday scenes, fitted frost, a scene builder and personal occasions. Public preview. |
|[MMM-MCHF-Wit](https://github.com/FoggEyez/MMM-MCHF-Wit) |[FoggEyez](https://github.com/FoggEyez) |Original offline humor, custom phrases and gentle text fades. Public preview. |
|[MMM-MD](https://github.com/AndreaGrandieri/MMM-MD) |AndreaGrandieri |Write Markdown. Render it on the MagicMirror². |
|[MMM-MTG](https://github.com/crisvdn/MMM-MTG) |crisvdn |Fetches a random MTG card on a configured interval and displays this. |
|[MMM-Mensamuc](https://github.com/wiesty/MMM-Mensamuc) |wiesty |Display daily menu 🍔🥕 information from the canteens of the Studierendenwerk München Oberbayern as well as some other canteens. |
|[MMM-Minigjenbruksstasjon](https://github.com/blixhavn/MMM-Minigjenbruksstasjon) |Blixhavn |Show opening hours for mobile recycling stations in Oslo, Norway. API free, so if it looks intresting, check to see if you can use it for your city too! |
|[MMM-Mopidy-MPD](https://github.com/coderpussy/MMM-Mopidy-MPD) |c0d3rpu55y |Uses MPD to show the state and playlist of your music player. Fork of MMM-MPD but restyled and additional with volume level and played time. |
|[MMM-MovingPortrait](https://github.com/fischi87/MMM-MovingPortrait) |fischi87 |Displays animated portrait videos with support for multiple portraits, rotation, smooth transitions, and customizable frame styles.<br>Perfect for creating a Hogwarts-style moving portrait gallery on your mirror! |
|[MMM-MP3Player](https://github.com/x3mEr/MMM-MP3Player) |x3mEr |Play music from folder. It's a remade [asimhsidd's MMM-MP3Player module](https://github.com/asimhsidd/MMM-MP3Player). |
|[MMM-MealieMenu](https://github.com/zanix/MMM-MealieMenu) |[zanix](https://github.com/zanix) |Displays a weekly meal menu from the [Mealie](https://mealie.io) recipe management app. |
|[MMM-MealieShoppingList](https://github.com/btoconnor/MMM-MealieShoppingList) |btoconnor |Displays your [Mealie](https://mealie.io) shopping list. |
|[MMM-Meniny](https://github.com/andersarstrand/MMM-Meniny) |andersarstrand |Display Swedish name of day. |
|[MMM-MotionControl](https://github.com/nischi/MMM-MotionControl) |Nischi |Control HDMI TV if some movement are detected from 3rd Party modules. |
|[MMM-MovieInfo](https://github.com/fewieden/MMM-MovieInfo) |fewieden |Display information about upcoming movies (title, cover, genre, rating, plot) or discover movies with custom filters. |
|[MMM-MovieListings](https://github.com/Tueti/MMM-MovieListings) |Tueti |Displays the currently airing top movies in theaters around you. |
|[MMM-MplayerRadio](https://github.com/Tom-Hirschberger/MMM-MplayerRadio) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Play m3u radio streams. Controllable by touch and notification. |
|[MMM-MplayerRadio-Advanced](https://github.com/meni555/MMM-MplayerRadio-Advanced) |meni555 |Radio with Spotify Connect and YouTube Music as entries in the station carousel. Fork of MMM-MplayerRadio. |
|[MMM-MPRIS2-WebSocket](https://github.com/buxxi/MMM-MPRIS2-WebSocket) |buxxi |Displays current playing media on a remote machine with a MPRIS2 capable player. |
|[MMM-mumble](https://github.com/ThePirateWhoSmellsOfSunflowers/MMM-mumble) |TPWSOS |Display users currently connected on the mumble server (murmur). |
|[MMM-MusicAssistant](https://github.com/egeekial/MMM-MusicAssistant) |[egeekial](https://github.com/egeekial) |Now-playing display (artist, album, song, progress, album art) for a Music Assistant server. |
|[MMM-MusicAssistant-Controller](https://github.com/bwente/MMM-MusicAssistant-Controller) |[bwente](https://github.com/bwente) |Displays the active queue, provides touch-enabled playback controls, switches between players, and launches configured playlists. |
|[MMM-MusicButler](https://github.com/jrettsch/MMM-MusicButler) |jrettsch |Displays new music releases from tracked artists on musicbutler.io. |
|[MMM-MyPlex](https://github.com/KunkmasterFlex/MMM-MyPlex) |KunkmasterFlex |A module that displays recently added and now streaming content straight from your Plex Media Server, beautifully formatted as rotating cards. |
|[MMM-MyTraktSeries](https://github.com/TheVieiraAkA/MMM-MyTraktSeries) |TheVieiraAkA |Display your show's watch progress in a private list in your [trakt.tv](https://trakt.tv) account. |
|[MMM-MyToyota](https://github.com/ottopaulsen/MMM-MyToyota) |ottopaulsen |Show status of your Toyota. |
|[MMM-MyVideoPlayer](https://github.com/justjim1220/MMM-MyVideoPlayer) |justjim1220|A video player with buttons to select a video to play. |
|[MMM-NameDay](https://github.com/richardfous/MMM-NameDay) |richardfous |Nameday module (multiple countries). |
|[MMM-Namnsdag](https://github.com/Menturan/MMM-Namnsdag) |[Menturan](https://github.com/Menturan) |Displays Swedish name of the day. |
|[MMM-NatureCalendar](https://github.com/mykle1/MMM-NatureCalendar) |Mykle1 |Simple calendar. Optional Rotating Nature Scenes. Optional color schemes. 17 different languages. |
|[MMM-Neko](https://github.com/bwente/MMM-Neko) |[bwente](https://github.com/bwente) |A classic animated cat for your mirror. |
|[MMM-NEO](https://github.com/cowboysdude/MMM-NEO) |cowboysdude  |Near Earth Objects passing by this week. Be afraid. Be VERY afraid! |
|[MMM-Nextcloud](https://github.com/schlomm/MMM-Nextcloud) |schlomm |Displayg random photos from your Nextcloud instance. |
|[MMM-next-episode](https://github.com/PierreGode/MMM-next-episode) |[Pierre Gode](https://github.com/PierreGode) |Display your upcomming show's and movies from your next-episode account. |
|[MMM-Nixie-Clock](https://github.com/nikobix/MMM-Nixie-Clock) |Nikobix |Simple virtual Nixie Clock. |
|[MMM-nixie-clock](https://github.com/Isaac-the-Man/MMM-nixie-clock) |[Isaac-the-Man](https://github.com/Isaac-the-Man) |Retro nixie clock display. |
|[MMM-OddEven](https://github.com/daterrell/MMM-OddEven) |daterrell |Shows something on odd, even, or both, days. |
|[MMM-OneDrive](https://github.com/hermanho/MMM-OneDrive) |[hermanho](https://github.com/hermanho) |Display your photos from Microsoft OneDrive. |
|[MMM-OnlineImagesViewer](https://github.com/NicholasRasi/MMM-OnlineImagesViewer) |[NicholasRasi](https://github.com/NicholasRasi) |Displays images from online URLs, useful for showing images from webcams. |
|[MMM-OnSpotifyDude](https://github.com/mezderman/MMM-OnSpotifyDude) |[mezderman](https://github.com/mezderman) |The Dude from The Big Lebowski providing some laid-back commentary on the currently playing song on Spotify. Using OpenAI LLM. |
|[MMM-OrbitalReentry](https://github.com/TouaregWarrior/MMM-OrbitalReentry) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays when satellites, spent rocket bodies and space debris are expected to re-enter Earth’s atmosphere. |
|[MM-orrery](https://github.com/hoyski/MM-orrery) |[hoyski](https://github.com/hoyski) |Display all of the planets and their current positions relative to the sun. |
|[MMM-OutfitCoach](https://github.com/guffisk7/MMM-OutfitCoach) |guffisk7 |Personal AI stylist: the mirror's camera takes a photo and a vision AI compliments your outfit and answers follow-up questions by voice or tap. Runs fully locally with Ollama and Whisper, no cloud and no API key. |
|[MMM-OverlayEffects](https://github.com/bl8demast3r/MMM-OverlayEffects) |[bl8demast3r](https://github.com/bl8demast3r) |It adds a seasonal overlay. |
|[MMM-Overwatch](https://github.com/retroflex/MMM-Overwatch) |retroflex |Shows stats for Overwatch players. |
|[MMM-PandorasMirror](https://github.com/spelinski/MMM-PandorasMirror) |spelinski |Streaming Pandora music. |
|[MMM-PaprikaMenu](https://github.com/kaelspencer/MMM-PaprikaMenu) |[kaelspencer](https://github.com/kaelspencer) |Displays a weekly meal menu from the Paprika Recipe Manager app. |
|[MMM-MagicReplicator](https://github.com/ivlovric/MMM-MagicReplicator) |[ivlovric](https://github.com/ivlovric) |Recipes collection as cards from local file or Paprika. |
|[MMM-parrot-or-gif](https://github.com/tjmnmk/MMM-parrot-or-gif) |[tjmnmk](https://github.com/tjmnmk) |Displays a parrot GIF or any other GIF on the screen. The GIF can be shown continuously or at specific intervals.|
|[MMM-PenPlotter](https://github.com/jbamford/MMM-PenPlotter) |[jbamford](https://github.com/jbamford) |Render mesmerizing line animations on your mirror. |
|[MMM-PetFinder](https://github.com/PhantomOffKanagawa/MMM-PetFinder) |PhantomOffKanagawa |All types of pets for adoption. Cat, dog, bird, horse, rabbit, reptile, smallfurry, barnyard. |
|[MMM-Photoprism](https://github.com/Brtrnd/MMM-Photoprism) |Brtrnd |Show pictures from Photoprism (local photo gallery). |
|[MMM-Photoprism2](https://github.com/HeikoGr/MMM-Photoprism2) |HeikoGr |Show pictures from Photoprism (local photo gallery). Adds Thumbnail API support and optimized resource management, such as a suspend feature, for improved performance. |
|[MMM-PhotoStack](https://github.com/Skarabaeus/MMM-PhotoStack) |Skarabaeus |Displays your photos as a stack of overlapping, slightly-rotated polaroid-style cards. |
|[MMM-piwigo-photo-wheel](https://github.com/nsieg/MMM-piwigo-photo-wheel) |[nsieg](https://github.com/nsieg) |Display photos downloaded from a [Piwigo](https://piwigo.org) photo library instance. |
|[MMM-Planet3D](https://github.com/Andoramb/MMM-Planet3D) |AndorAmb |Renders a rotating, photorealistic 3D planet using three-globe and Three.js. |
|[planetrise](https://github.com/croxis/planetrise) |croxis |Display the rise and set times of the planets. |
|[MMM-PlexNowPlaying](https://github.com/glitch452/MMM-PlexNowPlaying) |glitch452 |Displays the list of playback sessions for a Plex Media Server. |
|[MMM-PlexSlideshow](https://github.com/PjTewkesbury/MMM-PlexSlideshow) |PJTewkesbury-GitHub |Displays images in the background one at a time, pulling the images from a PLEX Media Server. |
|[MMM-PopulationClock](https://github.com/mykle1/MMM-PopulationClock) |Mykle1 |Live World Population Clock. |
|[MMM-PokemonGOEvents](https://github.com/bigfoott/MMM-PokemonGOEvents) |[bigfoott](https://github.com/bigfoott) |Displays current or upcoming Pokemon GO Events. Event data is scraped from [LeekDuck](https://www.leekduck.com/events). |
|[MMM-profile](https://github.com/kurtern84/MMM-profile) |[Kurtern84](https://github.com/kurtern84) |A simple module to show a profilpicture with your name and wheater report. |
|[MMM-Pure-Snow](https://github.com/ptornhult/MMM-Pure-Snow) |ptornhult |Another snow plugin to improve your winter experience. |
|[MMM-Quiz](https://github.com/Dennis-Rosenbaum/MMM-Quiz) |[Dennis-Rosenbaum](https://github.com/Dennis-Rosenbaum) |Add a multiple choice quiz. Random questions are loaded using the [Trivia API](https://the-trivia-api.com). |
|[MMM-Quotable](https://github.com/dfanica/MMM-Quotable) |dfanica |Display random quotes using the [Quotable API](https://github.com/lukePeavey/quotable). Filters quotes by max length and tags. |
|[MMM-QuoteOuns](https://github.com/FabienBounoir/MMM-QuoteOuns) |[FabienBounoir](https://github.com/FabienBounoir) |Display rotating quotes in 14 languages from 250+ categories, with a layout that adapts to any region. Works offline from cache, no dependencies. [Online config generator](https://quote-ouns.vercel.app/magicmirror). |
|[MagicMirror-QuoteCatalog](https://github.com/salpar/MagicMirror-QuoteCatalog) |salpar |Displays a random quote from various movies, books, and people. |
|[MMM-RandomPhoto](https://github.com/skuethe/MMM-RandomPhoto) |skuethe |Load a random photo from picsum. Originally by diego-vieira, now with support for local paths and NextCloud shares. |
|[MMM-NextcloudPhotos](https://github.com/bohemtucsok/MMM-NextcloudPhotos) |bohemtucsok |Display Nextcloud photos as fullscreen background with smooth crossfade transitions. OAuth2 authentication, smart image resizing with sharp, Raspberry Pi optimized. |
|[MMM-RandomYouTubePlayer](https://github.com/justjim1220/MMM-RandomYouTubePlayer) |justjim1220 |Load a playlist into a YouTube player, AND shuffle the videos in the playlist. |
|[MMM-Recyclecollection](https://github.com/dierckxtom/MMM-Recyclecollection) |Tom Dierckx |Display trashcollection days from DIFTAR service in Belgium. |
|[MMM-rbtv-sendeplan](https://github.com/juliankern/MMM-rbtv-sendeplan) |[juliankern](https://github.com/juliankern) |Displays the live timetable of the German pop culture TV/Streaming channel RocketBeansTV. |
|[MMM-Recipe](https://github.com/cowboysdude/MMM-Recipe) |Cowboysdude |Displays a new recipe everyday. |
|[MMM-Reddit](https://github.com/kjb085/MMM-Reddit) |kjb085 |Displays top level content from Reddit in either headlines or image based display types. |
|[MMM-Reddito](https://github.com/bittiez/MMM-Reddito) |bittiez |Shows specified subreddits(Text only), can have multiple instances. |
|[MMM-RedditKarma](https://github.com/rcberg3/MMM-RedditKarma) |rcberg3 |A simple module to display user karma from Reddit.com. |
|[MMM-Rijks](https://github.com/73cirdan/MMM-Rijks) |73cirdan |Show exhibits of the Rijks Museum. |
|[MMM-RottenTomatoes](https://github.com/AdamMoses-GitHub/MMM-RottenTomatoes) |AdamMoses-GitHub |Displays the Rotten Tomatoes meter score for the current box office and movies coming soon. |
|[MMM-RocketLeagueZ](https://github.com/Zeprakadebra/MMM-RocketLeagueZ) |Zeprakadebra |Displays Rocket League Stats. |
|[MMM-S3Photos](https://github.com/uphillcheddar/MMM-S3Photos) |[uphillcheddar](https://github.com/uphillcheddar) |Displays image & video files from AWS S3, comes with setup script to set up AWS resources. Addtional features include, attributation labels, video autoplay with optional mute, and various layout options. <br> Supported Formats: <br>- Video: MP4, WebM, OGG, MOV, AVI, MKV, M4V. <br>- Images: JPG, JPEG, PNG, GIF, WebP |
|[MMM-SearchLight](https://github.com/mykle1/MMM-SearchLight) |Mykle1 |Screensaver. |
|[MMM-Screencast](https://github.com/kevinatown/MMM-Screencast) |kevinatown |Cast a video from your phone to your mirror (currently can only cast YouTube). |
|[MMM-ScriptScheduler](https://github.com/ralberth/MMM-ScriptScheduler) |ralberth |Run a set of command-line scripts on a cron schedule and display an icon to differentiate. |
|[MMM-Scrobbler](https://github.com/PtrBld/MMM-Scrobbler) |PtrBld |Display the current playing song from Spotify, ITunes and Co. |
|[MMM-SeasonalBorders](https://github.com/elentophanes/MMM-SeasonalBorders) |[elentophanes](https://github.com/elentophanes) |Animated border around the whole screen that follows the seasons: Christmas lights, growing frost, cherry blossom, spiderwebs, aurora, a train and more. |
|[MMM-SimpleText](https://github.com/SaltyRiver/MMM-SimpleText) |SaltyRiver |Simple and plain text module with some minor formatting options. Can also display content from text files with multiple lines. |
|[MMM-slamfm-playing-now](https://github.com/ngnijland/MMM-slamfm-playing-now) |[ngnijland](https://github.com/ngnijland) |Show what's currently playing now on the dutch radio station Slam!. |
|[MMM-Snake](https://github.com/superuserx/MMM-Snake) |superuserx |Play the retro game Snake on your mirror using your smartphone. |
|[MMM-Snow](https://github.com/MichMich/MMM-Snow) |MichMich |More realistic snow plugin to improve your winter experience. |
|[MMM-SolarPicture](https://github.com/grenagit/MMM-SolarPicture) |Grena |Display the last Solar Dynamics Observatory (SDO) picture. |
|[MMM-Solarwatt](https://github.com/wiiare/MMM-Solarwatt) |wiiare |Displays live data, battery status and cumulative daily values for Solarwatt PV systems. |
|[MMM-Space](https://github.com/grabenhenrich/MMM-Space) |grabenhenrich |Adds vertical space (as HTML div) between modules. |
|[MMM-SpacePopulation](https://github.com/TouaregWarrior/MMM-SpacePopulation) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays the number of people currently in space, with a breakdown by space station and a rotating crew list showing country flags, space agencies, spacecraft and days since launch. |
|[MMM-SpaceX](https://github.com/koxm/MMM-SpaceX) |koxm |Show the previous and upcoming launches of SpaceX rockets. |
| [MMM-SpinTheWheel](https://github.com/dentrass/MMM-SpinTheWheel) |[dentrass](https://github.com/dentrass) |Spin a random record from your Discogs collection with a realistic vinyl wheel and mobile remote interface. |
|[MMM-Spotify](https://github.com/skuethe/MMM-Spotify) |skuethe |Spotify Controller - with device and account switch buttons, easy volume change via touch and much more. |
|[MMM-SpotifyConnectUI](https://github.com/CatoAntonsen/MMM-SpotifyConnectUI) |CatoAntonsen |Display information from Spotify Connect e.g. cover, artist and track information. |
|[MMM-SpotifyHelper](https://github.com/victor-paumier/MMM-SpotifyHelper) |victor-paumier |Add events to MMM-Spotify to manage volume and playlists. |
|[MMM-SteamFriends](https://github.com/th3pajay/MMM-SteamFriends) |th3pajay |Displays steam friends, statuses, games in-progress with rating and time played. |
|[MMM-SteamPlaytime](https://github.com/buxxi/MMM-SteamPlaytime) |buxxi |Displays time spent on games on Steam for a specific user. |
|[MMM-SteamDeals](https://github.com/badubada/MMM-SteamDeals) |badubada |Displays current Steam deals. Companion to MMM-SteamUpcoming |
|[MMM-SteamUpcoming](https://github.com/badubada/MMM-SteamUpcoming) |badubada |Displays upcoming Steam games. Companion to MMM-SteamDeals |
|[MMM-SpotifyReleases](https://github.com/Ruud14/MMM-SpotifyReleases) |[Ruud14](https://github.com/Ruud14) |Displays the latest releases from your favorite spotify artists. |
|[MMM-stoic-quotes](https://github.com/pal-thomassen/MMM-stoic-quotes) |pal-thomassen |Display a stoic quote at a given interval or time of day. |
|[MMM-SynologyPhotos](https://github.com/zarif98/MMM-SynologyPhotos) |zarif98 |Display photos from your Synology library as a slideshow. Supports personal Space, albums, folders, size presets, and auto refreshes. |
|[MMM-SynPhotoSlideshow](https://github.com/spydersoft-consulting/MMM-SynPhotoSlideshow) |spydersoft-consulting | Show full screen slideshow in background using images from Synology Photos. |
|[MMM-TautulliActivity](https://github.com/derekn/MMM-TautulliActivity) |derekn |Displays the currently playing Plex stream activity from [Tautulli](https://tautulli.com). |
|[MMM-TautulliLatest](https://github.com/Snille/MMM-TautulliLatest) |[Snille](https://github.com/Snille) |Show the latest added Movies and TV-Series Episodes from Tautulli (Plex). |
|[MMM-text-clock](https://github.com/ngnijland/MMM-text-clock) |[ngnijland](https://github.com/ngnijland) |A clock which shows the time as text. |
|[MMM-TextPerWeek](https://github.com/retroflex/MMM-TextPerWeek) |retroflex |Shows a different text each week. |
|[MMM-TheSpaceDevs](https://github.com/AlexMNet/MMM-TheSpaceDevs) |[AlexMNet](https://github.com/AlexMNet) |Display upcoming rocket launch data from TheSpaceDevs API in a table or detail view. |
|[MMM-TicketEvents](https://github.com/frankhu-2021/MMM-TicketEvents) |frankhu-2021 |Shows your TicketMaster events in your area. |
|[MMM-TimeTreeEvent](https://github.com/sabo10o29/MMM-TimeTreeEvent) |sabo10o29|Shows your TimeTree event. |
|[MMM-TriviaQOTD](https://github.com/GeeYouEss/MMM-TriviaQOTD) |GeeYouEss |Displays daily trivia questions from Ivy Tech's educational website with an interactive toggle to reveal/hide answers. Auto-hides answer after 10 seconds. |
|[MMM-TvheadendDVR](https://github.com/XBCreepinJesus/MMM-TvheadendDVR) |[CreepinJesus](https://github.com/XBCreepinJesus) |Show your upcoming Tvheadend recordings. |
|[MMM-TweetsByTimelineOrList](https://github.com/AdamMoses-GitHub/MMM-TweetsByTimelineOrList) |AdamMoses-GitHub |Displays tweets a few at a time from a user's home timeline or list. |
|[MMM-TwitchAlert](https://github.com/WilliamFitzjohn/MMM-TwitchAlert) |[WilliamFitzjohn](https://github.com/WilliamFitzjohn) |Get notified when your favourite Twitch streamers go live. |
|[MMM-TwitchStats](https://github.com/Didi-Tools/MMM-TwitchStats) |[DidiLaRaye](https://github.com/DidiLaRaye) |Get real-time Follower, Subscriber and Viewers for your own Twitch Channel. |
|[MMM-TwitterTrendsByPlace](https://github.com/AdamMoses-GitHub/MMM-TwitterTrendsByPlace) |AdamMoses-GitHub |Displays the Twitter Trending Topics for a given place or city, as well as showing the tweet volume for each topic. |
|[MMM-social-counter](https://github.com/ngnijland/MMM-social-counter) |[ngnijland](https://github.com/ngnijland) |Displays the follower count of a Twitter user of choice. |
|[PlutoTime](https://github.com/croxis/PlutoTime) |croxis |Display the next time on a clear morning or evening that you can go outside and experience the brightness of high noon on Pluto. |
|[random_quotes](https://github.com/KirAsh4/random_quotes) |KirAsh4 |Display random quotes from brainyquote. |
|[MMM-RandomQuotes](https://github.com/Jacopo1891/MMM-RandomQuotes) |[Jacopo1891](https://github.com/jacopo1891) |Display a random quote from various authorship using Ninjas API. |
|[MMM-SimpleBackgroundSlideshow](https://github.com/muhammedsaidckr/MMM-SimpleBackgroundSlideshow) |[muhammedsaidckr](https://github.com/muhammedsaidckr) |Display a simple, customizable background slideshow. |
|[MMM-teamspeak3](https://github.com/Thlb/MMM-teamspeak3) |Thlb |Display client list of a Teamspeak3 server. |
|[twitControl](https://github.com/Blastitt/twitControl) |Blastitt |Display your Twitter feed. |
|[MMM-Udvaronc](https://github.com/balassy/MMM-Udvaronc) |[balassy](https://github.com/balassy) |Displays Hungarian compliments from [Udvaronc](https://udvaronc.hu). |
|[MMM-Unsplash](https://github.com/parnic/MMM-Unsplash) |parnic |Display a random image from Unsplash categories. |
|[MMM-UpcomingMovies](https://github.com/PakshalGada/MMM-UpcomingMovies) |PakshalGada |Displays upcoming movies using TMDB API. |
|[MMM-UselessFacts](https://github.com/yourdawi/MMM-UselessFacts) |[Dawi](https://github.com/yourdawi) |Display a random useless fact (eng/ger). |
|[MMM-VESAR](https://github.com/ilsegs/MMM-VESAR) |ilsegs |Displays upcoming trash collection dates for Vestfold kommune. |
|[MMM-VideoPlayer](https://github.com/asimhsidd/MMM-VideoPlayer) |Asimsidd |Playing video from any device on the same network. |
|[MMM-Videoplayer](https://github.com/Snille/MMM-Videoplayer) |[Snille](https://github.com/Snille) |Play a video file (from local folder or internet) in any region. The module will pause the video when hidden and resume when shown. You can also pause and play by using notifications. |
|[MMM-VocabularyTrainer](https://github.com/fewieden/MMM-VocabularyTrainer) |[fewieden](https://github.com/fewieden) |Learn new languages on your MagicMirror². |
|[MMM-Volume](https://github.com/Anonym-tsk/MMM-Volume) |Anonym-tsk |Control volume of MagicMirror². |
|[MMM-volumio-playing](https://github.com/mrdis/MMM-volumio-playing) |mrdis |Displays what a Volumio device is currently playing. |
|[WallberryTheme](https://github.com/raywo/WallberryTheme) |raywo |Re-themes MagicMirror² to look like a beautiful digital photo wall display. It adds a new font, styles, redesigned clock and weather displays, and rotating background image pulled from unsplash.com. |
|[MMM-WebHookAlerts](https://github.com/PjTewkesbury/MMM-WebHookAlerts) |PJTewkesbury-GitHub |Displays HTTP POST webhook notifications on screen and supports templates for alert message formatting. |
|[MMM-Wallpaper](https://github.com/kolbyjack/MMM-Wallpaper) |kolbyjack |Rotates through wallpapers from Bing or Reddit. |
|[MMM-Wallpaper](https://github.com/jupadin/MMM-Wallpaper) |[jupadin](https://github.com/jupadin) |Display images from Unsplash as wallpapers. |
|[MMM-Worldclock](https://github.com/ulrichwisser/MMM-Worldclock) |ulrichwisser |Display local time of several locations. |
|[MMM-WorldClockMap](https://github.com/bwente/MMM-WorldClockMap)|[bwente](https://github.com/bwente) |Display clocks for multiple time zones with an optional real-time day/night world map. |
|[MMM-WordClock-Native](https://github.com/frankturban/MMM-WordClock-Native) |frankturban |Native German WordClock module. |
|[MMM-XboxFriends](https://github.com/iamktothek/MMM-XboxFriends) |iamktothek |See your online xbox friends, and their games and party status. |
|[MMM-XKCD](https://github.com/jupadin/MMM-XKCD) |[jupadin](https://github.com/jupadin) |Displays either the daily XKCD comic or a random XKCD comic. |
|[MMM-yijv](https://github.com/jdonge/MMM-yijv) |jdonge |Instead of default compliments with classical poems, just supports Chinese. 随机产生一句古诗词。. |
|[MMM-YoLink](https://github.com/lindsaycole/MMM-YoLink) |[lindsaycole](https://github.com/lindsaycole) |Integrate with YoLink Sensors. |
|[MMM-YouTube-API](https://github.com/HolmstromL/MMM-YouTube-API) |HolmstromL |Enables easy integration of YouTube videos. |
|[MMM-YouTube-Live-Stream](https://github.com/ngnijland/MMM-YouTube-Live-Stream) |[ngnijland](https://github.com/ngnijland) |Check if a YouTube channel if streaming. If it is, it plays the live stream. |
|[MMM-YT-SubCount](https://github.com/choffmann/MMM-YT-SubCount) |[choffmann](https://github.com/choffmann) |Show the subscription from Youtube Channel. |


### Finance

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-Actual](https://github.com/trumpetx/MMM-Actual) |trumpetx |Display financial balances from Actual Budget. |
|[MMM-AVStock](https://github.com/lavolp3/MMM-AVStock) |lavolp3 |Display stock prices and charts using Yahoo Finance API. |
|[MMM-CurrencyArg](https://github.com/consus2903/MMM-CurrencyArg) |consus2903 |Display the dollar price in real time. |
|[MMM-eToro](https://github.com/owensy/MMM-eToro) |Owensy |Display your eToro portfolio summary, including total equity, current profit/loss, and percentage gains in real-time. |
|[MMM-FamZoo](https://github.com/trumpetx/MMM-FamZoo) |trumpetx |Display FamZoo balances. |
|[MMM-FlyBy](https://github.com/Thomas-Mildner/MMM-FlyBy) |Thomas-Mildner |Animates custom images flying across your screen. |
|[MMM-Helium-Wallet](https://github.com/hayseedbyte/MMM-Helium-Wallet) |hayseedbyte |Display your helium wallet balance and value (in your chosen currency). |
|[MMM-Jast](https://github.com/jalibu/MMM-Jast) |jalibu & KristjanESPERANTO |A simple but powerful vertical, horizontal or static stock ticker based on Yahoo's finance API. Supports international stocks, crypto currencies and index symbols. No API key required. |
|[MMM-Markets](https://github.com/KristijanS99/MMM-Markets) |KristijanS99 |Display stocks and currency pairs with line charts in three layouts (rows, tiles, featured). Exchange rates from the European Central Bank need no key; stocks use your own free Tiingo or Alpha Vantage key. |
|[MMM-MCHF-Tide](https://github.com/FoggEyez/MMM-MCHF-Tide) |[FoggEyez](https://github.com/FoggEyez) |US economic releases via FRED with clear reporting periods; requires Python 3. Public preview. |
|[MMM-MktIndex](https://github.com/thess/MMM-MktIndex) |thess |Display market indices using (free) Yahoo Finance API. |
|[MMM-NFTcollections](https://github.com/TemianMihai/MMM-NFTcollections) |TemianMihai |Display details about a NFT collection. |
|[MMM-Nordic-Electrical-Spot-Prices](https://github.com/cSharpBastard/mmm-nordic-electrical-spot-prices) |[cSharpBastard](https://github.com/cSharpBastard) |Display current electrical spot prices in northern Europe (also works in Germany). |
|[MMM-Polymarket](https://github.com/ItsMeBrille/MMM-Polymarket) |[ItsMeBrille](https://github.com/ItsMeBrille) |Displays top Polymarket events from a chosen tag in a nice card. |
|[MMM-PreciousMetals](https://github.com/Fifteen15Studios/MMM-PreciousMetals) |Fifteen15Studios |Displays prices of select precious metals and commodities, like gold and silver. Retrieves information from API provided by [api.metals.live](https://api.metals.live). |
|[MMM-Questrade](https://github.com/Daniel1145/MMM-Questrade) |Daniel1145 |Displays your Questrade positions. |
|[MMM-Sbanken](https://github.com/reidarw/MMM-Sbanken) |reidarw |Displaying transactions and account balance from Sbanken (Norway). |
|[MMM-SingleStock](https://github.com/balassy/MMM-SingleStock) |balassy |Displays the stock price of a single company without any fancy animation. |
|[MMM-Stock](https://github.com/hakanmhmd/MMM-Stock) |hakanmhmd |Displays current stock prices of companies using YAHOO FINANCE API. |
|[MMM-stocks](https://github.com/elaniobro/mmm-stocks) |elaniobro |Display a scrolling stocks ticker. |
|[MMM-Trading212](https://github.com/KristijanS99/MMM-Trading212) |KristijanS99 |Display your Trading 212 portfolio in three layouts (summary, holdings, featured): total, all-time return, today's change and price lines. Uses your own API key; read-only. Unofficial, not affiliated with Trading 212. |
|[mmm-uah-currency](https://github.com/wzooff/mmm-uah-currency) |wzooff |Display UAH currency from bank.gov.ua. |
|[MMM-YNAB](https://github.com/thesoftwarejedi/MMM-YNAB) |thesoftwarejedi |Displays categories of your choosing from your YNAB budget. |

### Health

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-ApothekenNotdienst](https://github.com/KristjanESPERANTO/MMM-ApothekenNotdienst) |KristjanESPERANTO |Display pharmacies that are on emergency duty in Germany. |
|[MMM-BabyBuddy](https://github.com/jualfoar/MMM-BabyBuddy) |[jualfoar](https://github.com/jualfoar) |Displays real-time baby tracking data from Baby Buddy: last feeding, sleep, diaper changes, and active timers. Supports multiple children with an auto-cycling carousel. |
|[MMM-Breathwork](https://github.com/yashatgit/MMM-Breathwork) |Yash |Quick Breathing Exercise to calm you down. |
|[MMM-DailyJuice](https://github.com/BerkSmash1984/MMM-DailyJuice) |BerkSmash1984 |Displays a random juice recipe daily, including the image, title, and ingredients. |
|[MMM-GoogleFit](https://github.com/fry0815/MMM-GoogleFit) |fry0815 |Display google fit daily step count and weights. |
|[MMM-Hevy](https://github.com/wathmal/MMM-Hevy) |[wathmal](https://github.com/wathmal) |Display strength training workout details and muscle split from Hevy workout tracker App. |
|[MMM-JustForTodayMeditation](https://github.com/LeftBrainCreated/MMM-JustForTodayMeditation) |LeftBrainCreated |Displays today's NA "Just For Today" Header. |
|[MMM-Libre2](https://github.com/DrWatson/MMM-Libre2) |DrWatson |Displays glucose readings and history through an unofficial LibreLinkUp cloud connection. |
|[MMM-Nightscout](https://github.com/bureus/MMM-Nightscout) |bureus |Keep track of blood glucose levels with ease. |
|[MMM-OneTouchReveal](https://github.com/Canonip/MMM-OneTouchReveal) |Canonip |Keep track of blood glucose levels measured with your LifeScan OneTouch Glucose Meter. |
|[MMM-Oura](https://github.com/erchenger/MMM-Oura) |[erchenger](https://github.com/erchenger) |Allows you to see last night's sleep data from your Oura sleep tracker. WIP. |
|[MMM-Oura2](https://github.com/themox/MMM-Oura2) |[themox](https://github.com/themox) |A more detailed Oura data display including readiness scores and heart rate data. |
|[MMM-Pregnancy](https://github.com/bibaldo/MMM-Pregnancy) |bibaldo |Allows you to get instant info of your developing pregnancy. |
|[MMM-PregnancyTracker](https://github.com/gowthamravichandran/MMM-PregnancyTracker) |gowthamravichandran |Tracks pregnancy progress and displays fetus images based on the current week of pregnancy. |
|[MMM-SkinAnalysis](https://github.com/syedali040205/MMM-SkinAnalysis) |[Saniya Afzali](https://github.com/SaniyaAfzali), [Krishnahitha Jagannatham](https://github.com/KrishnahithaJagannatham) |Performs skin analysis and detects skin defects like acne, pimples, and dark circles, then suggests relevant products and natural remedies. |
|[MMM-SmokeFree](https://github.com/ChrisF1976/MMM-SmokeFree) |[ChrisF1976](https://github.com/ChrisF1976) |Helps you visualize your progress after quitting smoking. |
|[MMM-SugarValue](https://github.com/balharrie/MMM-SugarValue) |balharrie |Displays last reading from your Dexcom G6 via the share API. |
|[MMM-TickRisk](https://github.com/Fleker/MMM-TickRisk) |fleker |Fetches and displays the Fordham Tri-State Tick Risk. |
|[MMM-UKSafetyAlerts](https://github.com/TouaregWarrior/MMM-UKSafetyAlerts) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays recent official food recalls, allergy alerts and consumer product safety notices. |
|[MMM-WaterReminder](https://github.com/thiagomides/MMM-WaterReminder) |thiagomides |A simple Water Reminder Module. |

### News / Information

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-AddressBook](https://github.com/Unclearogre/MMM-AddressBook) |[Uncle Roger](https://github.com/Unclearogre) |Display an Address Book type listing. It can be used as a simple address book or for any sort of data that can be fit into such a layout. |
|[MMM-affluences](https://github.com/kahllenny/MMM-affluences) |kahllenny |Shows the occupancy rate of a place using affluences. |
|[MMM-AINews](https://github.com/supermem613/MMM-AINews)|supermem613 |Fetches RSS feeds and displays AI-generated summaries using the GitHub Copilot API. |
|[MMM-air-raid-monitor-ua](https://github.com/PavlenkoM/MagicMirror-air-raid-monitor-ua) |PavlenkoM |Shows the current status of air raid sirens in Ukraine. |
|[MMM-AntarcticIcebergTracker](https://github.com/TouaregWarrior/MMM-AntarcticIcebergTracker) |[TouaregWarrior](https://github.com/TouaregWarrior) |Tracks Antarctica’s largest monitored icebergs using US National Ice Center data. Features rotating iceberg profiles, a polar map, dimensions, surface area, geographical coordinates, drift direction, estimated speed, historical area changes and size comparisons with familiar geographical locations. |
|[MMM-anotherNewsFeed](https://github.com/MMRIZE/MMM-anotherNewsFeed) |MMRIZE |Modified version of the default newsfeed module. |
|[MMM-APSystemsEZ1](https://github.com/yourdawi/MMM-APSystemsEZ1) |Dawi |Local monitoring of your APsystems EZ1 microinverter. |
|[MMM-Archaeology](https://github.com/TouaregWarrior/MMM-Archaeology) |[TouaregWarrior](https://github.com/TouaregWarrior) |Discover the history beneath your feet. Explore archaeological finds from across the UK, including ancient coins, jewellery, pottery and tools, with genuine photographs, historical periods and discovery locations tailored to your local area. |
|[MMM-Blitzer](https://github.com/yourdawi/MMM-Blitzer) |[Dawi](https://github.com/yourdawi) |Show radar traps around based on blitzer.de. |
|[MMM-CrisisInformationSweden](https://github.com/Pejjo/MMM-CrisisInformationSweden) |Pejjo |News feed from the **Swedish** Government Crisis Information (krisinformation.se). |
|[MMM-CustomTable](https://github.com/Unclearogre/MMM-CustomTable) |[Uncle Roger](https://github.com/Unclearogre) |Display static info in an HTML table. |
|[MMM-CyberSecurityNews](https://github.com/gueguet/MMM-CyberSecurityNews) |[gueguet](https://github.com/gueguet) |This module allows you to display the last news about Cyber Security. |
|[MMM-DailyStoic](https://github.com/SmolinskiP/MMM-DailyStoic) |MrRoot |Your everyday stoic quote. |
|[MMM-Earthquake](https://github.com/TouaregWarrior/MMM-Earthquake) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays the latest earthquakes worldwide using USGS data, with colour-coded magnitudes, locations, depths and event times. Features configurable magnitude thresholds, geographic filtering, significant earthquake alerts, new event highlighting and rolling 24-hour statistics. |
|[MMM-EarthquakeAlerts](https://github.com/dathbe/MMM-EarthquakeAlerts) |dathbe |This module allows you to display alerts for earthquakes near a chosen location. |
|[MMM-EarthquakeMonitor](https://github.com/rcollie/MMM-EarthquakeMonitor) |rcollie |This module allows you to display global earthquake data from the USGS. |
|[MMM-Ecosia-Tree-Counter](https://github.com/rehne/MMM-Ecosia-Tree-Counter) |rehne |Displays the tree counter from [Ecosia](https://ecosia.org). |
|[MMM-Ecowatt](https://github.com/tttooommm56/MMM-Ecowatt) |[tttooommm56](https://github.com/tttooommm56) |Graphical and textual informations from [Ecowatt](https://www.monecowatt.fr). |
|[MMM-eshopspecials](https://github.com/mariosgouros/MMM-eshopspecials) |MSg |Display the daily special deal from [eshopspecials.gr](https://www.eshopspecials.gr/) — including the product image, price, and description. |
|[MMM-Ethos](https://github.com/Helpi90/MMM-Ethos) |Helpi90 |Displays the rig infos from [Ethos API](http://ethosdistro.com). |
|[MMM-Flatastic](https://github.com/joschi27/MMM-Flatastic) |joschi27 |Displays information from the [flatastic](https://www.flatastic-app.com) commune management app. |
|[MMM-FrenchHoroscope](https://github.com/Amand-M/MMM-FrenchHoroscope) |Amand-M |Show your horoscope of the day, the week or the month on your MagicMirror². Currently only in French. |
|[MMM-FossilWatch](https://github.com/TouaregWarrior/MMM-FossilWatch) |[TouaregWarrior](https://github.com/TouaregWarrior) |Identifies the prehistoric life recorded near your location. Configure your latitude and longitude to explore recorded fossils from the surrounding area, from ancient marine organisms to later prehistoric animals. |
|[MMM-FoodTrucks](https://github.com/st3v0rr/MMM-FoodTrucks) |[st3v0rr](https://github.com/st3v0rr) |Integrates the [Craftplaces API](https://api.craftplaces.com) to show Foodtrucks in a surrounding area. |
|[MMM-GoogleSheetToTable](https://github.com/supermem613/MMM-GoogleSheetToTable)|supermem613 |Fetches a public Google Sheet and displays a filtered table of matching entries |
|[MMM-HLTV](https://github.com/Helpi90/MMM-HLTV) |Helpi90 |Show CS:GO matches provided by HLTV. |
|[JIR-Tarifa-luz](https://github.com/jirsis/JIR-tarifa-luz) |[jirsis](https://github.com/jirsis) |Shows the different ranges of electricity prices in Spain during the day. |
|[MMM-IsraelNews](https://github.com/neshkoli/MMM-IsraelNews) |[neshkoli](https://github.com/neshkoli) |Displays latest news headlines from RSS feeds and presenting it with a vertical scrolling. |
|[MMM-LesJoiesDuCode](https://github.com/Tomadelostacos/MMM-LesJoiesDuCode) |Tomadelostacos |Displays the last post from Les Joies Du Code, or TheCodingLove (The english version). |
|[MMM-Kermis](https://github.com/htilburgs/MMM-Kermis) |HTilburgs |Displays upcoming Carnivals (Kermissen), adding through a Webinterface (only Dutch version). |
|[MMM-LeagueOfLegends](https://github.com/JulianEgbert/MMM-LeagueOfLegends) |Julian |Displays your rank in League Of Legends, as well as a match history of your recent games. |
|[MMM-LoadShedding](https://github.com/qunu/MMM-LoadShedding) |[Qunu](https://github.com/qunu) |Display the expected power cut periods throughout the day. |
|[MMM-Mastodon](https://github.com/KristjanESPERANTO/MMM-Mastodon) |KristjanESPERANTO |Bring the thrill of [Mastodon](https://mastodon.social) – a decentralized social network where you can toot, connect, and build vibrant communities across the open fediverse – to your mirror: Display timelines, hashtags, and profiles with media thumbnails, QR codes, and rotating posts. |
|[MMM-NewsAPI](https://github.com/mumblebaj/MMM-NewsAPI) |[mumblebaj](https://github.com/mumblebaj) |Get news from [newsapi.org](https://newsapi.org). |
|[MMM-NewsAPI](https://github.com/totoluto/MMM-NewsAPI) |[totoluto](https://github.com/totoluto) |Get top headlines from [newsapi.org](https://newsapi.org). |
|[MMM-News-QR](https://github.com/nischi/MMM-News-QR) |Nischi |Add a QR Code with the link to the showing Newsfeed (Default Newsfeed Module). |
|[MMM-NINA](https://github.com/jalibu/MMM-NINA) |jalibu & KristjanESPERANTO |Client implementation for German NINA Warn API. Supports alerts of KatWarn, Biwapp and Mowas. |
|[MMM-NOKElectricityForecast](https://github.com/AndreasHagman/MMM-NOKElectricityForecast) |Andreas Hagman |Norwegian electricity prices forecast. |
|[MMM-NuclearPower](https://github.com/TouaregWarrior/MMM-NuclearPower) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays how much electricity each British nuclear station is supplying and when offline units are expected back. |
|[MMM-Oelpreise](https://github.com/eckonator/MMM-Oelpreise) |[Eckonator](https://github.com/eckonator) |The module displays oil prices for the current year based on Chart.js and the API of heizoel24.de. |
|[MMM-OpeningHours](https://github.com/mumblebaj/MMM-OpeningHours) |[mumblebaj](https://github.com/mumblebaj) |Display places opening hours. |
|[MMM-OnThisDay](https://github.com/nkl-kst/MMM-OnThisDay) |[nkl-kst](https://github.com/nkl-kst) |Display historical events from Wikipedia based on the current date. |
|[MMM-OnThisDayWikiApi](https://github.com/slugmuffin/MMM-OnThisDayWikiApi) |[slugmuffin](https://github.com/slugmuffin) |Display historical events from Wikipedia based on the current date using the Wikimedia API. Can display as list or newsfeed style. |
|[MMM-PlaceInfo](https://github.com/njwilliams/MMM-PlaceInfo) |njwilliams |Displays brief information (flag, weather, exchange rate) about multiple locations at once. |
|[MMM-Pelletpreise](https://github.com/eckonator/MMM-Pelletpreise) |[Eckonator](https://github.com/eckonator) |The module displays pellet prices for the current year based on Chart.js and the API of heizpellets24.de. |
|[MMM-RedAlert](https://github.com/Moran-k/MMM-RedAlert) |Moran-k |Displays Israeli missile alerts (Tzeva Adom / צבע אדום) as a full-screen overlay using the official Pikud HaOref API. Filters by location and alert category. Auto-dismisses after 90 seconds. |
|[MMM-Reddit-News-Ticker](https://github.com/hayseedbyte/MMM-Reddit-News-Ticker) |[hayseedbyte](https://github.com/hayseedbyte) |Horizontal scrolling news ticker using reddit r/news titles to avoid clickbait. |
|[MMM-Russianwarship](https://github.com/uncleLem/MMM-Russianwarship) |[uncleLem](https://github.com/uncleLem) |The total losses of the russian occupier since the full-scale invasion in Ukraine, per General Staff of the Armed Forces of Ukraine. |
|[MMM-Ticknews](https://github.com/cowboysdude/MMM-Ticknews) |Cowboysdude |A news ticker. It shows one headline at a time from any news feeds you like, with how long ago it was posted and where it came from. On a touch mirror, tap a headline to read its summary. |
|[MMM-UKReservoirs](https://github.com/TouaregWarrior/MMM-UKReservoirs) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays how full selected UK reservoirs are and how they compare with last year. |
|[MMM-UnderYourFeet](https://github.com/TouaregWarrior/MMM-UnderYourFeet) |[TouaregWarrior](https://github.com/TouaregWarrior) |A location-aware geology module. BGS regional bedrock, formation, age and superficial deposits. Schematic layers, geological period context. Nearby borehole records on a single independently rotating slide. Nearby mines and collieries, independently rotated and filtered by distance. |
|[MMM-VolcanoWatch](https://github.com/TouaregWarrior/MMM-VolcanoWatch) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays selected volcanic activity around the world from NOAA Aviation Weather Center and the Smithsonian / USGS Weekly Volcanic Activity Report. |
|[MMM-WebKnox](https://github.com/webknox/MMM-WebKnox) |[webknox](https://github.com/webknox) |Shows WebKnox answer cards: the week's weather, sunrise and the moon, on this day in history, a joke, or the answer to an everyday question, in English, German, French, Spanish, Portuguese and Italian. Needs a free WebKnox API key (50 answers a day). |
|[MMM-WeeklySchedule](https://github.com/pinsdorf/MMM-WeeklySchedule) |pinsdorf |Display weekly recurring timetables such as class schedules. |
|[MMM-wiki](https://github.com/mihairinzis/MMM-wiki) |mrinzis |Displays random Wikipedia snippets. |
|[MMM-Year-Progress](https://github.com/ryck/MMM-Year-Progress) |ryck |Track the progress of the current year / month. |

### Productivity

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-AHBoodschappen](https://github.com/nduijvelshoff/MMM-AHBoodschappen) |nduijvelshoff |Shows your open [Albert Heijn](https://www.ah.nl) (Dutch supermarket) order with its delivery day, or your shopping list when no order is open. Read-only; uses the unofficial API of the AH app. |
|[MMM-Airtable](https://github.com/yashatgit/MMM-Airtable) |Yash |Display tables from Airtable. |
|[MMM-AnyList](https://github.com/codetheweb/MMM-AnyList) |codetheweb |Display a list from the AnyList app. |
|[MMM-Bring](https://github.com/rkorell/MMM-Bring) |[Dr. Ralf Korell](https://github.com/rkorell/) |Display a Bring! shopping list in a flexible view and touch support. |
|[MMM-BringList](https://github.com/rseidt/MMM-bringList) |rseidt |Display a Bring! shopping list in a tabular view. |
|[MMM-CalDAV-Tasks](https://github.com/Coernel82/MMM-CalDAV-Tasks) |Coernel82 |Displays ToDo list(s) from NextCloud Tasks app and other ical / CalDav sources. Task can be toggled and sent back to the server, styling options and more filter options. Formerly this module was called MMM-Nextcloud-Tasks. |
|[MMM-Chores](https://github.com/PierreGode/MMM-Chores) |PierreGode |Manage and keep track of your household chores. |
|[MMM-ChoresMachine](https://github.com/Jhonte/MMM-ChoresMachine) |Jhonte |Shows what's due today in your [Chores Machine](https://choresmachine.com) lists, with whose turn it is, and stays quiet when nothing is. Needs Chores Machine Pro. |
|[MMM-FamilyChores](https://github.com/jonyo/MMM-FamilyChores) |jonyo |Track family chores with personal tasks, rotating daily assignments that cycle through family members on completion, configurable family-wide summary and per-person views, interactive on-mirror checkboxes, and a web-based admin panel with activity history and optional PIN protection. |
|[MMM-FastNotes](https://github.com/polarbearjngl/MMM-FastNotes) |polarbearjngl |Can be used for adding notes using fast and easy web interface. |
|[MMM-GoogleDocs-Notes](https://github.com/No3x/MMM-GoogleDocs-Notes) |No3x |Display notes from a Google Doc. |
|[MMM-GoogleKeep](https://github.com/taxilof/MMM-GoogleKeep) |taxilof |Displays one list from Google Keep. |
|[MMM-GoogleTasks](https://github.com/spydersoft-consulting/MMM-GoogleTasks) |Spydersoft Consulting |Display Google Tasks with Planned View. |
|[MMM-HATodo](https://github.com/PeanutToes6/MMM-HATodo) |PeanutToes6 (https://github.com/PeanutToes6) |Displays a Home Assistant to-do list on your mirror and cycles through pages when the list is long. |
|[MMM-iCal-ToDo](https://github.com/nixnuex/MMM-iCal-ToDo) |nixnuex |Display non-completed ToDos from an iCal source like CalDAV or the Task App in ownCloud or Nextcloud. |
|[MMM-iCloudReminders](https://github.com/scottwalshnz/MMM-iCloudReminders) |scottwalshnz |Display Apple Reminders, including multi-list support. |
|[MMM-Memo](https://github.com/schnibel/MMM-Memo) |schnibel |Add one to many memo notes ("post-it look & feel"). Content is manageable through HTTP get requests. |
|[MMM-MicrosoftToDo](https://github.com/thobach/MMM-MicrosoftToDo) |thobach |Displays your Microsoft To Do tasks on your mirror. |
|[MMM-MyTasklist](https://github.com/htilburgs/MMM-MyTasklist) |HTilburgs |Simple task list, adding tasks through webpage. |
|[MMM_ncdeck](https://github.com/motey/MMM_ncdeck) |motey |Viewer for Nextcloud Deck app decks. |
|[MMM-NeedList](https://github.com/johnster000/MMM-NeedList) |johnster000 |Displays a shared household need/shopping list on your mirror. Add items from any device through the built-in admin web interface — they appear on the mirror immediately. When you've picked something up, tap it on the mirror to cross it off; after 60 seconds it's removed and logged to history. |
|[MMM-NoteBridgeDisplay](https://github.com/voldsom2102/MMM-NoteBridgeDisplay) |voldsom2102 |Display notes from your Note Bridge Android app directly on your MagicMirror, with automatic syncing and customizable display options. |
|[MMM-NoteTaker](https://github.com/joanaz/MMM-NoteTaker) |joanaz |Display your notes stored by Alexa skill [Note Taker](https://github.com/joanaz/AS-NoteTaker). |
|[MMM-Notion](https://github.com/choffmann/MMM-Notion) |choffmann |Display your Notion database. |
|[MMM-RescueTime](https://github.com/Duske/MMM-RescueTime) |Duske |Show your daily time spent using your digital devices with [RescueTime](https://www.rescuetime.com). |
|[MMM-StorH](https://github.com/SkogDev/MMM-StorH) |SkogDev |A shopping list module for users of the StorH app. |
|[MMM-Tasklist](https://github.com/johnster000/MMM-Tasklist) |johnster000 |Displays household members and their assigned tasks on the mirror, with admin interface. |
|[MMM-Tasks](https://github.com/AliceNewsum/MMM-Tasks) |AliceNewsum |Displays Google Tasks split into active (due today or overdue) and backlog sections. Overdue tasks are highlighted in amber so nothing slips through the cracks. |
|[MMM-Timetagger](https://github.com/tderflinger/MMM-Timetagger) |TD |Shows the latest hours tracked by the time tracking application Timetagger. |
|[MMM-Todoist](https://github.com/cbrooker/MMM-Todoist) |CBrooker |Displays your todos from Todoist. |
|[MMM-TodoList](https://github.com/tomoki13/MMM-TodoList) |tomoki13 |Create To do list tasks with touch screen interface. |
|[MMM-Trello](https://github.com/benjaminflessner/MMM-Trello) |benjaminflessner |This module can show [Trello](https://trello.com) cards on your mirror. |

### Religion

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-BibleVerseClock](https://github.com/Tydyrium/MMM-BibleVerseClock) |Tydyrium |Display a new verse per minute corresonding to the current time, from <https://bible.helloao.org/docs/>. |
|[MMM-DailyBibleVerse](https://github.com/arthurgarzajr/MMM-DailyBibleVerse) |Arthur Garza |Display the verse of the day from <www.biblegateway.com>. |
|[MMM-DailyBuddhismWisdom](https://github.com/anthpham/MMM-DailyBuddhismWisdom) |anthpham |Display a daily bit of Buddhist wisdom from Thich Nhat Hanh's "Your True Home". |
|[MMM-DailyLDSVerse](https://github.com/bccmba/MMM-DailyLDSVerse) |bccmba |Displays daily verse from one of the four LDS scriptures. |
|[MMM-DailyPower](https://github.com/oemel09/MMM-DailyPower) |oemel09 |Display the bible verse of the day from [DailyPower](https://dailypower.oemel09.de). |
|[MMM-DailyUnreachedPeopleGroup](https://github.com/MStoltzfus/MMM-DailyUnreachedPeopleGroup) |[MStoltzfus](https://github.com/MStoltzfus) |Display the "Unreached of the Day" data from [Joshua Project](www.joshuaproject.net/pray/unreachedoftheday/today). |
|[MMM-DagelijksWoord](https://github.com/wctimmer/MMM-DagelijksWoord) |Wim Timmer |Display the **dutch** verse of the day from <www.dagelijkswoord.nl>. |
|[MMM-ELMPrayerTime](https://github.com/moinahmed001/MMM-ELMPrayerTime) |Moin Ahmed |Displays praying times from East London Mosque in London. |
|[MMM-hukamnama](https://github.com/harv-singh/MMM-hukamnama) |[harv-singh](https://github.com/harv-singh) |This module loads the latest Hukamnama from Sri Harmandir Sahib powered by the GurbaniNow API: <https://github.com/GurbaniNow/api>. |
|[MMM-IPT](https://github.com/uok825/MMM-IPT) |uok825 |Displays Islamic Prayer Times for the place you want. |
|[MMM-Losung](https://github.com/ms-zone-41/MMM-Losung) |[ms-zone-41](https://github.com/ms-zone-41) |Display the Losung and the Lehrtext of the day from [Die Losungen](https://www.losungen.de), the German daily Bible texts of the Herrnhuter Brüdergemeine. |
|[MMM-MataChuan](https://github.com/Hcreak/MMM-MataChuan) |Hcreak |Chinese online godfather NM$L Sun Xiaochuan. |
|[MMM-Moed](https://github.com/supermem613/MMM-Moed) |supermem613 |A compact moed agenda. |
|[MMM-MyPrayerTimes](https://github.com/htilburgs/MMM-MyPrayerTimes) |HTilburgs |MyPrayerTimes is a simple module, that calculate prayer times for any location around the world, based on a variety of calculation methods currently used in Muslim communities using the Aladhan API. |
|[MMM-PrayerTime](https://github.com/slametps/MMM-PrayerTime) |[Slamet PS](https://github.com/slametps) |Displays moslem praying time with Adhan recital. |
|[MMM-RandomQuranAyah](https://github.com/slametps/MMM-RandomQuranAyah) |[Slamet PS](https://github.com/slametps) |Display ayah/verse of Qur'an randomly. |
|[MMM-shabbat](https://github.com/sheyabernstein/MMM-shabbat) |SheyaBernstein |Display shabbat times for the current week and optionally hide all modules. |
|[MMM-ShulSchedule](https://github.com/supermem613/MMM-ShulSchedule) |supermem613 |Displays a Shul's schedule from ShulCloud. |
|[MMM-Yahrzeit](https://github.com/supermem613/MMM-Yahrzeit) |supermem613 |Displays Yahrzeit (anniversary of a death according to the Jewish calendar). |
|[MMM-Zmanim](https://github.com/supermem613/MMM-Zmanim) |supermem613 |Displays Zmanim (Jewish calendar information). |

### Sports

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-AllsvenskanStandings](https://github.com/retroflex/MMM-AllsvenskanStandings) |retroflex |Shows the current standings of Allsvenskan (the top Swedish football league). |
|[MMM-AFL](https://github.com/jlcloudtea/MMM-AFL) |jlcloudtea |Displays Australian Football League (AFL) scores, fixtures, and upcoming games. |
|[MMM-Biathlon](https://github.com/2hdlockness/MMM-Biathlon) |[2hdlockness](https://github.com/2hdlockness) |Displays biathlon race results and upcoming events. It relies on the official biathlon API to provide up-to-date information. |
|[MMM-BiathlonResults](https://github.com/grenagit/MMM-BiathlonResults) |Grena |Display the current biathlon results (World Cup and IBU Cup). |
|[MMM-BracketEngine](https://github.com/msimon360/MMM-BracketEngine)|msimon360 |Displays a mirrored knockout tournament bracket for any sport. |
|[MMM-CHAMPIONSQUEUE-LEADERBOARD](https://github.com/xadamxk/MMM-CHAMPIONSQUEUE-LEADERBOARD) |[xadamxk](https://github.com/xadamxk) |Displays LOL Champions Queue standings. |
|[MMM-Celtic-OnThisDay](https://github.com/gitgitaway/MMM-Celtic-OnThisDay) |[gitgitaway](https://.github.com/gitgitaway) |Shows a ticker tape banner at the bottom of the mirror detailing historical events in Celtic Fc`s history which occured on this day. |
|[MMM-CollegeFootballTop25](https://github.com/AdamMoses-GitHub/MMM-CollegeFootballTop25) |AdamMoses-GitHub |Displays the Top 25 College Football Teams (USA) based on the Associated Press Polling. |
|[MMM-CricketScores](https://github.com/dsouzadrian/MMM-CricketScores) |[dsouzadrian](https://github.com/dsouzadrian) |Display cricket scores for ongoing live cricket matches. |
|[MMM-Cricket-Scores](https://github.com/Dennis-Rosenbaum/MMM-Cricket-Scores) |[Dennis-Rosenbaum](https://github.com/Dennis-Rosenbaum) and [GertperdZA](https://github.com/gertperdZA) |Display cricket scores and automatically loop through them. |
|[MMM-Cricket-Live-Score](https://github.com/souravj96/MMM-Cricket-Live-Score) |[souravj96](https://github.com/souravj96) |Display live cricket scores with team logos in a beautiful scoreboard format using Cricbuzz RapidAPI. |
|[MMM-CTFd](https://github.com/ItsMeBrille/MMM-CTFd) |[ItsMeBrille](https://github.com/ItsMeBrille) |Display live scoreboard and team standings from CTFd leaderboards. |
|[MMM-DEL](https://github.com/meni555/MMM-DEL) |meni555 |German ice hockey league (DEL): schedule, live scores and playoff series. Based on MMM-NHL. |
|[MMM-euro2024](https://github.com/0m4r/MMM-euro2024) |0m4r |Display live scores of Euro 2024 football games. |
|[MMM-Formula1](https://github.com/ianperrin/MMM-Formula1) |ian |Display the driver standings from the current Formula 1 season. |
|[MMM-F1](https://github.com/jupadin/MMM-F1) |[jupadin](https://github.com/jupadin) |Displays the current driver standings of the current Formula 1 season. |
|[MMM-FieldHockey-FFH](https://github.com/mmourcia/MMM-FieldHockey-FFH) |[mmourcia](https://github.com/mmourcia) |Display field hockey french rankings. |
|[MMM-FIFAWorldCup](https://github.com/msimon360/MMM-FIFAWorldCup) |msimon360 |Displays the FIFA World Cup Bracket - live. |
|[MMM-GConnect](https://github.com/tderflinger/MMM-GConnect) |[td](https://github.com/tderflinger) |Display sports data from your Garmin Connect(tm) account. |
|[MMM-GENTLEMATE-ESPORT](https://github.com/FabienBounoir/MMM-GENTLEMATE-ESPORT) |fabienbounoir |Displays the upcoming matches for the Esport Gentlemate team. |
|[MMM-GHIN](https://github.com/C-Deck/MMM-GHIN) |[C-Deck](https://github.com/C-Deck) |Display your official USGA Ghin handicap. |
|[MMM-Handball-Netz](https://github.com/tschumel/MMM-handball-netz) |[tschumel](https://github.com/tschumel) |Display results and standings of your favorite German handball league. Supporting all leagues from amateur up to HBL. |
|[MMM-IMSA](https://github.com/skylinrcr01/MMM-IMSA) |[skylinrcr01](https://github.com/skylinrcr01) |Shows the upcoming IMSA endurance races, along with expanded data on the next race. |
|[MMM-Liquipedia-Matches](https://github.com/buxxi/MMM-Liquipedia-Matches) |buxxi |Displays current and upcoming pro matches in different e-sport games from Liquipedia (dota2, cs, lol etc). |
|[MMM-LiveTennis](https://github.com/livetennisapi/MMM-LiveTennis) |[livetennisapi](https://github.com/livetennisapi) |Shows live tennis scores from the ATP, WTA, Challenger and ITF tours, using the [Live Tennis API](https://livetennisapi.com). |
|[MMM-LOLESPORTS-SCHEDULES](https://github.com/xadamxk/MMM-LOLESPORTS-SCHEDULES) |[xadamxk](https://github.com/xadamxk) |Display League of Legends league schedules. |
|[MMM-LOLESPORTS-STANDINGS](https://github.com/xadamxk/MMM-LOLESPORTS-STANDINGS) |[xadamxk](https://github.com/xadamxk) |Display League of Legends league standings. |
|[MMM-MLB-Scoreboard](https://github.com/jclarke54/MMM-MLB-Scoreboard) |[jclarke54](https://github.com/jclarke54) |Display the days Major League Baseball games. |
|[MMM-MotoGPStandings](https://github.com/mariosgouros/MMM-MotoGPStandings) |[MSg](https://github.com/mariosgouros) |Display the current world championship standings for MotoGP, Moto2, Moto3 or MotoE. |
|[MMM-MyScoreboard](https://github.com/dathbe/MMM-MyScoreboard) |dathbe |Display scores for your favorite teams from many major sports. |
|[MMM-MyStandings](https://github.com/dathbe/MMM-MyStandings) |dathbe |Display standings and rankings for your favorite leagues and divisions from many major sports, including Olympics. |
|[MMM-MyTeams-Adventskalender](https://github.com/gitgitaway/MMM-MyTeams-Adventskalender) |[gitgitaway](https://.github.com/gitgitaway) |Celtic FC themed advent calendar that takes you on a journey through the clubs 138year history. Easily customisable for other clubs/themes. |
|[MMM-MyTeams-Clock](https://github.com/gitgitaway/MMM-MyTeams-Clock) |[gitgitaway](https://.github.com/gitgitaway) |Displays an analogue clock superimposed upon your teams club crest.|
|[MMM-MyTeams-Fixtures](https://github.com/gitgitaway/MMM-MyTeams-Fixtures) |[gitgitaway](https://.github.com/gitgitaway) |Displays upcoming fixtures for all leagues that your team is participating in and allows you to have an automated cycling display of "All" or "Home" or "Away" fixtures. |
|[MMM-MyTeams-Honours](https://github.com/gitgitaway/MMM-MyTeams-Honours) |[gitgitaway](https://.github.com/gitgitaway) |Displays a graphical depction of all the major trophys your team has won.|
|[MMM-MyTeams-LeagueTable](https://github.com/gitgitaway/MMM-MyTeams-LeagueTable) |[gitgitaway](https://.github.com/gitgitaway) |Displays League Tables for the FIFA World Cup 2026, UEFA League Competitions and most Major Football Leagues worldwide, allows you to have an automated cycling display of the leauges you wish to follow. |
|[MMM-MyTeams-DriveToMatch](https://github.com/gitgitaway/MMM-MyTeams-DriveToMatch) |[gitgitaway](https://.github.com/gitgitaway) |Displays your teams next fixture and a summary of the fastest/shrtest driving route from your Lat/Lon to the match venue. Uses the free Tom Tom API. Works for most Soccer teams. |
|[MMM-NBA](https://github.com/jupadin/MMM-NBA) |[jupadin](https://github.com/jupadin) |Display scores of National Basketball Association. |
|[MMM-NFL](https://github.com/fewieden/MMM-NFL) |fewieden |Display scores of National Football League (optional voice-control). |
|[MMM-NHL](https://github.com/parnic/MMM-NHL) |parnic |Display scores of National Hockey League. |
|[MMM-NRL](https://github.com/EwwYumYuck/MMM-NRL) |ewwyumyuck |Displays NRL (National Rugby League) match scores and information. |
|[MMM-OlympicGames](https://github.com/fewieden/MMM-OlympicGames) |fewieden |Displays the medals for olympic games. |
|[MMM-OLYMPIC-MEDALS](https://github.com/taylornoss/MMM-OLYMPIC-MEDALS) |[taylornoss](https://github.com/taylornoss) |Displays the medals for the Olympic games. Works for both summer and winter Olympics. |
|[MMM-PGA](https://github.com/dathbe/MMM-PGA) |[dathbe](https://github.com/dathbe) |Displays PGA leaderboards, tournaments, and rankings. |
|[MMM-Promiedos](https://github.com/matiasmtl/MMM-promiedos) |[matiasmtl](https://github.com/matiasmtl) |Displays Argentinian main soccer league (LPF) rankings for both zones, A and B. |
|[MMM-Rugby](https://github.com/mumblebaj/MMM-Rugby) |mumblebaj |Display Rugby World Rankings and Upcoming Matches and results. |
|[MMM-SHL](https://github.com/bureus/MMM-SHL) |bureus |Display stands of Svenska Hockey Ligan (SHL). |
|[MMM-SleeperNFL](https://github.com/jackmeyer/MMM-SleeperNFL) |jackmeyer |Displays your [Sleeper](https://sleeper.com) fantasy football matchup with live updating scores. |
|[MMM-SoccerLiveScore](https://github.com/0m4r/MMM-SoccerLiveScore) |0m4r |Display live scores of your favorite football leagues/competitions. |
|[MMM-soccer](https://github.com/fewieden/MMM-soccer) |fewieden |Display standings from European Soccer (Football) leagues (optional voice-control). |
|[MMM-Speedway](https://github.com/LukasKlose/MMM-Speedway) |[LukasKlose](https://github.com/LukasKlose) |Display the tables of the Polish Speedway Leagues (PGE Ekstraliga, I. Liga Żużlowa , II. Liga Żużlowa). |
|[MMM-VALORANTE-BANNER](https://github.com/FabienBounoir/MMM-VALORANT-BANNER) |[fabienbounoir](https://github.com/FabienBounoir) |Displays Valorant Esports matches in a continuous scrolling ticker with live scores and schedules. |
|[MMM-VALORANTESPORTS-SCHEDULES](https://github.com/xadamxk/MMM-VALORANTESPORTS-SCHEDULES) |[xadamxk](https://github.com/xadamxk) |Display Valorant Esports league schedules. |

### Transport / Travel

|Title |Maintainer |Description |
|:-|:-:|:-|
|[mmm-abfahrten](https://github.com/luschmar/mmm-abfahrten) |luschmar |Displays departure times from given stops for public transport service in Switzerland, this uses the unoffical [search.ch API](https://search.ch/timetable/api/help). |
|[MMM-AtbSanntid](https://github.com/Springvar/MMM-AtbSanntid) |Springvar |Unofficial module showing departure times from given stops for the public transport service in Trøndelag, Norway - AtB. |
|[MMM-Autobahn](https://github.com/JockeyDoe/MMM-Autobahn) |JockeyDoe |Traffic warnings for the German Autobahn. |
|[MMM-Avinor](https://github.com/kagjerde/MMM-Avinor) |KAG |Avinor flight schedule for airports in Norway. |
|[MMM-BartTimes](https://github.com/falafel2222/MMM-BartTimes) |Alex Goldstein |Bay Area Rapid Transit (BART) departure times. |
|[MMM-BCFerries](https://github.com/stonecrown/MMM-BCFerries) |stonecrown |Displays the current info for scheduled sailings of specified BC Ferries route. |
|[MMM-BdxBus](https://github.com/kuitin/MMM-BdxBus) |[kuitin](https://github.com/kuitin) |Hour bus station of Bordeaux. |
|[MMM-Bensinpriser](https://github.com/ItsMeBrille/MMM-Bensinpriser) |[ItsMeBrille](https://github.com/ItsMeBrille) |Display current fuel prices at your nearest gas station in Norway. |
|[MMM-Bixi](https://github.com/nictruong/MMM-Bixi) |[Nicolas Truong](https://github.com/nictruong) |Displays the number of available bikes and electric bikes on any Bixi stations in Montreal. |
|[MMM-Bluebikes](https://github.com/jschless/MMM-Bluebikes) |[jschless](https://github.com/jschless) |Displays the number of available bikes at selected stations of the Boston public bike system (Bluebikes). |
|[MMM-Bluelinky2](https://github.com/ilenhart/MMM-Bluelinky2) |ilenhart |Displays some of your Hyundai's data on your mirror. |
|[MMM-BMWCarData](https://github.com/hamsil/MMM-BMWCarData) |hamsil |Display data and map with position and most recent route for your BMW or MINI. |
|[MMM-Bubi](https://github.com/balassy/MMM-Bubi) |[balassy](https://github.com/balassy) |Displays the number of available bikes on the selected stations of the Budapest public bike system (aka MOL Bubi). |
|[MMM-bustimes](https://github.com/73cirdan/MMM-bustimes) |cirdan |Display Dutch bus and some other public transports for a targeted set of bus stops. |
|[MMM-Bysykkel](https://github.com/JonasTriki/MMM-Bysykkel) |[JonasTriki](https://github.com/JonasTriki) |Display the availability of the city bikes around in Norway from A to B. |
|[MMM-Caltrain](https://github.com/efritz09/MMM-Caltrain) |efritz09 |Caltrain (San Francisco Bay Area) status monitoring. |
|[MMM-Caltrain](https://github.com/zzflops/MMM-Caltrain) |zzflops |Display departure times or estimated time to departure for the selected Caltrain station. |
|[MMM-ClosestFlight](https://github.com/rc7/MMM-ClosestFlight) |RC7 |Displays the closest aircraft's callsign and altitude using ADS-B data. |
|[MMM-CoupEscooters](https://github.com/bogomips/MMM-CoupEscooters) |Bogomips |Display COUP e-scooters around you and sort them by distance. It works for Berlin and other cities. |
|[MMM-CracowMPK](https://github.com/wkra/MMM-CracowMPK) |wkra |Real time tram departure from selected stop in Cracow (Poland). |
|[MMM-CTA](https://github.com/NateDee/MMM-CTA) |[NateDee](https://github.com/NateDee) |Displays arrival times for the Chicago Transit Authority 'L' system buses and trains. |
|[MMM-CTA](https://github.com/JHWelch/MMM-CTA) |[JHWelch](https://github.com/JHWelch) |Arrival times for Chicago Transit Authority buses and trains. Supports multiple bus and/or train stops. |
|[MMM-Ctan](https://github.com/Infinitte/MMM-Ctan) |[Infinitte](https://github.com/Infinitte) |Arrival times for Andalusian Transport Consortium. |
|[MMM-CuandoLlega](https://github.com/bibaldo/MMM-CuandoLlega) |bibaldo |Real time bus information from Rosario, Santa Fe, Argentina. |
|[MMM-DBF](https://github.com/Helpi90/MMM-DBF) |Helpi90 |Display train arrivals/departures (unofficial frontend for db navigator) with details for Germany. |
|[MMM-DBF-Navigator](https://github.com/Pascal-nie/MMM-DBF-Navigator) |[Paschke](https://github.com/Pascal-nie) |Display real time Deutsche Bahn train departures, including delays, from one or more selected stations. |
|[MMM-DCMetroTrains](https://github.com/rroach3753/MMM-DCMetroTrains) |[Rickey Roach](https://github.com/rroach3753) |Displays live Washington DC Metro train arrivals (and MetroBus too!) and active service alerts using the WMATA API.
|[MMM-DCMetroTimes](https://github.com/kyle-kelly/MMM-DCMetroTimes) |[Kyle Kelly](https://github.com/kyle-kelly) |A fork of [MMM-DCMetroTrainTimes](https://github.com/AdamMoses-GitHub/MMM-DCMetroTrainTimes) (above) that also displays arrival times for buses. |
|[MMM-DCMetroTrainTimes](https://github.com/AdamMoses-GitHub/MMM-DCMetroTrainTimes) |AdamMoses-GitHub |Displays the arrival time of trains to any station in the Washington DC subway metro system (WMATA) as well as incidents reported for any of the line colors. |
|[MMM-DeLijn](https://github.com/wouter-heerwegh/MMM-DeLijn) |[wouter-heerwegh](https://github.com/wouter-heerwegh) |Retrieves live timings of busses for a specific bus stop. |
|[MMM-DisneyWaitTimes](https://github.com/gberg927/MMM-DisneyWaitTimes) |[gberg927](https://github.com/gberg927) |Displays ride wait times at the Disney World Parks. |
|[MMM-Dorba-Trails](https://github.com/drventure/MMM-Dorba-Trails) |[drventure](https://github.com/drventure) |Display status of mountain bike trails via the trailforks.com website. |
|[MMM-DSBDepartures](https://github.com/SyS64760/MMM-DSBDepartures) |sys64760 | Danish public transport departures (Rejseplanen API). |
|[MMM-DVB](https://github.com/skastenholz/MMM-DVB) |skastenholz |Station monitor for the Dresden/Germany local transport (DVB) bus, tram and train system. |
|[DWD-RealtimeIrishRail](https://github.com/DavidLSmyth/DWD-RealtimeIrishRail) |DavidLSmyth |Display Realtime Irish Rail data for a targeted station. |
|[MMM-EFA-Bayern](https://github.com/meni555/MMM-EFA-Bayern) |meni555 |Live public transport departures for Bavaria (AVV, MVV, VGN, ...) via the Bahnland Bayern EFA API. |
|[MMM-EFA-departures](https://github.com/sourceforge807/MMM-EFA-departures) |sourceforge807 |Station monitor for local transport companies using the EFA system. |
|[emt](https://github.com/jirsis/emt) |[jirsis](https://github.com/jirsis) |Estimated arrival time and distance Madrid buses. |
|[MMM-Elvira](https://github.com/balassy/MMM-Elvira) |balassy |Displays Hungarian public train departure times using real-time data from the "Elvira" service provided by the Hungarian national railway company (MÁV). |
|[MMM-EMTValencia](https://github.com/raulbalanza/MMM-EMTValencia) |raulbalanza |Get estimations for bus stops in the city of Valencia (Spain). |
|[MMM-Entur-tavle](https://github.com/Arve/MMM-Entur-tavle) |Arve |Display public transport information/departure boards for any public transport in Norway. |
|[MMM-Flights](https://gitlab.com/khassel/MMM-Flights) |[karsten13](https://gitlab.com/karsten13) |Displays current flights in a defined area with a map containing the plane positions. |
|[MMM-FlightsAbove](https://github.com/E3V3A/MMM-FlightsAbove) |[E:V:A](https://github.com/E3V3A) |A flight radar that display airplane/flight details of what is currently flying in the airspace above some location. |
|[MMM-FlightDeals](https://github.com/TouaregWarrior/MMM-FlightDeals) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays affordable flights to destinations you might not have considered. Set your budget, departure airports and preferred dates, then let the mirror find your next adventure. The inspiration was an annual challenge with workmates: where can we fly for £100 return for a short break? |
|[MMM-FlightTracker](https://github.com/tbouron/MMM-FlightTracker) |[tbouron](https://github.com/tbouron) |Use ADS-B systems to track and display nearby planes. |
|[MMM-FlightsOverhead](https://github.com/Jcurrie314/MMM-FlightsOverhead) |[Jcurrie314](https://github.com/Jcurrie314) |Shows flights overhead using OpenSky API. |
|[MMM-Fuel](https://github.com/fewieden/MMM-Fuel) |fewieden |Display gas station prices. |
|[MMM-FuelNorway](https://github.com/matskkolstad/MMM-FuelNorway) |matskkolstad |Display Norwegian fuel prices using the Drivstoff App API. |
|[MMM-Fuel-NSW](https://github.com/bughaver/MMM-Fuel-NSW) |[bughaver](https://github.com/bughaver) |Get real-time fuel prices from over 800 NSW service stations. |
|[MMM-Futar](https://github.com/balassy/MMM-Futar) |[balassy](https://github.com/balassy) |Displays Budapest public transport information directly from the Futár webservice. |
|[MMM-Gas](https://github.com/cowboysdude/MMM-Gas) |cowboysdude |Display gas station prices in the USA. |
|[MMM-GasPricesPT](https://github.com/Fneves7/MMM-GasPricesPT) |[Fneves7](https://github.com/Fneves7) |Display the cheapest gas station prices in Portugal. |
|[MMM-GeoTracking](https://github.com/asimhsidd/MMM-GeoTracking) |[asimhsidd](https://github.com/asimhsidd) |Geo-track a moving object on the map by continuously listening to a pubnub channel where the publisher (example file attached) has to publish the new location (lat, lon) as and when moves. |
|[MMM-GoogleMaps-Tracking](https://github.com/MartinGris/MMM-GoogleMaps-Tracking) |[MartinGris](https://github.com/MartinGris) |Tracking of multiple objects on a google map. Position can be updated by a notification. |
|[MMM-GoogleMapsTraffic](https://github.com/ChrisF1976/MMM-GoogleMapsTraffic) |ChrisF1976 |Displays a Google map, centred at provided coordinates, with traffic information. |
|[MMM-google-route](https://github.com/mrdis/MMM-google-route) |mrdis |Displays the two best routes from an origin to a destination, using Google Directions API. |
|[MMM-GoogleTrafficTimes](https://github.com/Jacopo1891/MMM-GoogleTrafficTimes) |[Jacopo1891](https://github.com/jacopo1891) |Lists travel times to requested locations taking into account Google traffic information with "classic view". |
|[MMM-gvb](https://github.com/TheAlexLichter/MMM-gvb) |[TheAlexLichter](https://github.com/TheAlexLichter) |Display real-time departure times for GVB (Amsterdam public transport) stops. |
|[MMM-GTAGasPrices](https://github.com/poonasor/MMM-GTAGasPrices) |[poonasor](https://github.com/poonasor) |Displays current and forecasted gas prices for the Greater Toronto Area (GTA) from CityNews. |
|[MMM-HAEV](https://github.com/robotfishe/MMM-HAEV) |robotfishe |Pull charging and range data from your EV via Home Assistant. Configurable entities to work with any HA vehicle integration. |
|[MMM-HH-LocalTransport](https://github.com/skuethe/MMM-HH-LocalTransport) |skuethe |Display local transport in Hamburg/Germany. |
|[MMM-HK-Transport-ETA](https://github.com/winstonma/MMM-HK-Transport-ETA) |[winstonma](https://github.com/winstonma) |Display Estimated Time of Arrival (ETA) of Hong Kong public transport. |
|[mm-hsl-timetable](https://github.com/ZakarFin/mm-hsl-timetable) |ZakarFin |Display departures for public transport in Helsinki region - Finland. |
|[MMM-iAmGoingThere](https://github.com/gitgitaway/MMM-iAmGoingThere) |gitgitaway |Designed for travelers and flight enthusiasts to track upcoming trips and visualize their past travel history, uses amChart5. |
|[MMM-ibako_busvision](https://github.com/Ryuto-dev/MMM-ibako_busvision) |Ryuto-dev |Shows upcoming bus departures for selected stops in the Mito area of Japan from the Ibaraki Kotsu Bus-Vision service. |
|[MMM-IDF-LOCALTRANSPORT](https://github.com/djey47/MMM-IDF-LOCALTRANSPORT) |[djey47](https://github.com/djey47) |Local transport in IDF (STIF) module based on [MMM-Paris-RATP-PG](https://github.com/da4throux/MMM-Paris-RATP-PG). |
|[MMM-IdF-Transport](https://github.com/FalseIlyu/MMM-IdF-Transport) |[FalseIlyu](https://github.com/FalseIlyu) |Display next bus/tramway/metro/train in the Paris/Ile-de-France region in France using IDFM API. |
|[MMM-idos](https://github.com/soyrubio/MMM-idos) |[soyrubio](https://github.com/soyrubio) |Display estimated departures for public transport stops in the Czech Republic. |
|[MMM-iHaveBeenThere](https://github.com/basti0001/MMM-iHaveBeenThere) |basti0001 |Visualizes the places where you have been traveled or intend to go. |
|[MMM-Ilevia-Lille](https://github.com/Jilano5/MMM-Ilevia-Lille) |Jilano5 |Time to the next buses, tramways from a list of stations / lines for Lille (Ilevia). |
|[MMM-imhdsk](https://github.com/Adman/MMM-imhdsk) |[Adman](https://github.com/Adman) |Display real-time estimations for public transport stops in Bratislava, Slovakia. |
|[MMM-JNV](https://github.com/michgue/MMM-JNV) |michgue |Station monitor for the Jena/Germany local transport (JNV) bus and tram. |
|[MMM-KVV](https://github.com/yo-less/MMM-KVV) |yo-less |Station monitor for the Karlsruhe/Germany local transport (KVV) bus, tram and train system. |
|[MMM-KVV-Trias](https://github.com/jkobber/MMM-KVV-Trias) |jkobber |Show Station Data for stations in the Karlsruhe Region pulled from the KVV Trias API. |
|[MMM-LAMetro](https://github.com/pbuabthong/MMM-LAMetro) |[pbuabthong](https://github.com/pbuabthong) |Shows real-time departures for LA Metro (Los Angeles, CA). |
|[MMM-Life360-Leaflet](https://github.com/DrWatson/MMM-Life360-Leaflet) |[DrWatson](https://github.com/DrWatson) |Displays every member of one Life360 circle on a map, with profile avatars, names, battery percentages, charging state, admin crowns, and the age of each location report.|
|[MMM-LiveRadar](https://github.com/Dresch360/MMM-LiveRadar) |Dresch360 |Live aircraft and helicopter radar with portrait and landscape layouts, hover details and flight trails. No receiver or API key required. |
|[MMM-LothianBuses](https://github.com/tbouron/MMM-LothianBuses) |[tbouron](https://github.com/tbouron) |Display live timetables for specific bus stops of Lothian buses network. |
|[MMM-Luxembourg-Public-Transport](https://github.com/uxigene/MMM-Luxembourg-Public-Transport) |uxigene |Luxembourg public transport departures in real time. |
|[MMM-lyft](https://github.com/kyle-kelly/MMM-lyft) |kyle-kelly |Estimated arrival times for lyft. |
|[MMM-MBTA](https://github.com/edward-shen/MMM-MBTA) |edward-shen |Displays information about a Massachusetts Bay Transportation Authority (MBTA) station, including upcoming arrivals and alerts and warnings. |
|[MMM-metlinkBus](https://github.com/BlueberryEggTart88/MMM-metlinkBus) |BlueberryEggTart |Displays live bus departure times for a specified stop within Wellington, New Zealand's Metlink public transport network. |
|[mmm-miami-transit](https://github.com/istvanfedak/mmm-miami-transit) |[istvanfedak](https://github.com/istvanfedak) |Displays the Miami Metrorail times for a given train station. |
|[MMM-MiBiciTuBici](https://github.com/bibaldo/MMM-MiBiciTuBici) |bibaldo |Displays the number of available bikes on the selected stations of Rosario, Santa Fe, Argentina public bike system (aka MOVI). |
|[MMM-MPKLodz](https://github.com/Xioner19/MMM-MPKLodz) |[Xioner19](https://github.com/Xioner19) |Displays real-time bus and tram departures for Łódź public transport (MPK Łódź). |
|[MMM-MTA-BusAlerts](https://github.com/avianto/MMM-MTA-BusAlerts) |[avianto](https://github.com/avianto) |Displays real-time service alerts for the New York City MTA Bus system. It includes the ability to filter alerts by specific bus route numbers. |
|[MMM-MTA-NextBus](https://github.com/tie624/MMM-MTA-NextBus) |Tie |Displays the arrival time of the next few buses for a particular bus stop. This is for the Metropolitan Transit Authority (MTA) in New York City. |
|[MMM-MTA-SubwayAlerts](https://github.com/avianto/MMM-MTA-SubwayAlerts) |[avianto](https://github.com/avianto) |Displays real-time service alerts for the New York City MTA Subway. It allows you to filter alerts by specific subway lines. |
|[MMM-MVG](https://github.com/KoblerS/MMM-MVG) |KoblerS |Display public transportation from Munich (MVG) in Germany. |
|[MMM-MVVWiesty](https://github.com/wiesty/MMM-MVVWiesty) |wiesty |Display public transport 🚐 from Munich in Germany. |
|[MMM-MyBMW](https://github.com/Jargendas/MMM-MyBMW) |Jargendas |Display data from MyBMW for your car. |
|[MMM-MyCommute](https://github.com/qistoph/MMM-MyCommute) |Jeff Clarke |Displays your commute times to several destinations. Highly configurable. [TomTom API Fork](https://github.com/poonasor/MMM-MyCommute) |
|[MMM-MyTransitTime](https://github.com/SageBrushes/MMM-MyTransitTime) |SageBrushes |Display step by step directions to a location and provide an estimated time of arrival using Google Maps API. |
|[MMM-MyTTC](https://github.com/jclarke0000/MMM-MyTTC) |Jeff Clarke |Displays Toronto Transit schedule for your selected routes and stops. |
|[MMM-MyVolvo](https://github.com/mazim-co/MMM-MyVolvo) |[mazim](https://github.com/mazim-co) |Displays information about your Volvo from the Volvo Connect API. |
|[MMM-Nantes-TAN](https://github.com/normyx/MMM-Nantes-TAN) |normyx |time to the next buses, tramways or navibus from a list of stations / lines for Nantes (TAN). |
|[MMM-NCTtimes](https://codeberg.org/drdisgust/MMM-NCTtimes) |dnmmrdr |Displays bus information for the Nottingham bus company, NCT. |
|[MMM-NesteBuss](https://github.com/ottopaulsen/MMM-NesteBuss) |ottopaulsen |Show how many minutes until the next bus(es) goes from given bus stops. |
|[MMM-nextbike](https://github.com/yo-less/MMM-nextbike) |yo-less |Station monitor for the nextbike bike-sharing network. |
|[MMM-NextTrains](https://github.com/CptMeetKat/MMM-NextTrains) |[CptMeetKat](https://github.com/CptMeetKat) |Display departures from Sydney train stations in NSW, Australia. |
|[MMM-NL-Busses](https://github.com/CE-Timmer/MMM-NL-Busses) |CE-Timmer |Display information about departures, trip duration and arrival times for Dutch pubic transport (excluding trains). |
|[MMM-NLDepartureTimes](https://github.com/vpilo/MMM-NLDepartureTimes) |vpilo |Shows departure times and delays of Dutch public transport in a configurable way. |
|[MMM-NMBS-Connection](https://github.com/Jan-Bart/MMM-NMBS-Connection) |Jan-Bart |Display upcoming trains between 2 NMBS/SNCB stations (Belgium). |
|[MMM-NsInfo](https://github.com/ItsCrotix/MMM-NsInfo) |ItsCrotix |Shows Dutch train departures from the NS (Dutch railways), based on a configurable train station. |
|[MMM-nstreinen](https://github.com/qistoph/MMM-nstreinen) |qistoph |Shows information on trains departuring a configurable Dutch trainstation. |
|[MMM-NexusMetroRTI](https://github.com/jcktwd/MMM-NexusMetroRTI) |jcktwd |Shows live estimates of train arrival times at stations along the Nexus Tyne and Wear Metro, located in the North-East of the UK. |
|[MMM-nyc-transit](https://github.com/elaniobro/MMM-nyc-transit) |elaniobro |Real-time MTA subway countdown clock for stations you choose. Configurable for marquee and or list view. |
|[MMM-OASABus](https://github.com/mariosgouros/MMM-OASABus) |MSg |Shows live bus and trolleybus arrival times for Athens public transport, powered by the [OASA Telematics API](https://oasa-telematics-api.readthedocs.io/en/latest/). |
|[MMM-oebb-station-board](https://github.com/mscharl/MMM-oebb-station-board) |Michael Scharl |Shows trains and other public transports for a configured ÖBB-Station. |
|[MMM-OneBusAway](https://github.com/jugler/MMM-OneBusAway) |Jesus Silva |Shows ETA for buses for a given stop using OneBusAway API. |
|[MMM-OsloCityBike](https://github.com/TobbenTM/MMM-OsloCityBike) |TobbenTM |Shows nearby CityBike stations in Oslo, and the number of bikes available at each. |
|[MMM-Paris-RATP-PG](https://github.com/da4throux/MMM-Paris-RATP-PG) |da4throux |Time to the next buses, metros, rers & tramways for Paris Network (RATP), along with: the traffic status for selected lines, the risk of rain in the next hour, autolib and velib stations status. |
|[MMM-PasadenaTransit](https://github.com/pbuabthong/MMM-PasadenaTransit) |[pbuabthong](https://github.com/pbuabthong) |Shows real-time departures for Pasadena Transit. |
|[MMM-pathtime](https://github.com/Comf0rTS1997/MMM-pathtime) |comf0rts |An unofficial module to show Port Autority Trans-Hudson(PATH) Train schedules. |
|[MMM-pekavm](https://github.com/ytmytm/MMM-pekavm) |ytmytm |Station monitor for tram and bus system in Poznań. |
|[MMM-PetrolPrices](https://github.com/TouaregWarrior/MMM-PetrolPrices) |[TouaregWarrior](https://github.com/TouaregWarrior) |Find the cheapest petrol and diesel near any UK postcode – no API key or subscription required. |
|[MMM-PGHBus](https://github.com/yuhanx0728/smart-mirror-bus-info) |yuhanx0728 |Real Time Pittsburgh bus information from Port Authority. |
|[MMM-PID](https://github.com/lucasbotka/MMM-PID) |lucasbotka |Displays real-time public transport departure boards from stops integrated into the PID (Prague Integrated Transport) system, using the free Golemio API. |
|[MMM-Planefinder](https://github.com/kds54/MMM-Planefinder) |kds54 |Display of planes currently overhead. |
|[MMM-PublicTransit](https://github.com/thariq-shanavas/MMM-PublicTransit) |thariq-shanavas |Public transit departure times from [Transit App](https://transitapp.com/), supporting 25 countries and 800+ cities. |
|[MMM-PublicTransportBerlin](https://github.com/deg0nz/MMM-PublicTransportBerlin) |deg0nz |Display departures for public transport in Berlin and Brandenburg (Covers VBB Area). |
|[MMM-PublicTransportHafas](https://github.com/KristjanESPERANTO/MMM-PublicTransportHafas) |KristjanESPERANTO |Displays departure information for public transportation in Germany and some other European countries. The [hafas-client](https://github.com/public-transport/hafas-client) is used to query the information. The interface of the Deutsche Bahn is used as standard, this includes most of the local networks with buses, trams, etc. However, [other hafas interfaces](https://github.com/public-transport/hafas-client/blob/main/p/readme.md) can also be used. |
|[MMM-PublicTransportHub](https://github.com/KristjanESPERANTO/MMM-PublicTransportHub) |KristjanESPERANTO |Displays public transport departures on your mirror, with broad international coverage. |
|[MMM-PublicTransportVVO](https://github.com/ostfilinchen/MMM-PublicTransportVVO) |ostfilinchen |Display live departures from public passenger transport service of the 'Verkehrsverbund Oberelbe' (VVO). |
|[MMM-RATP](https://gitlab.com/closingin/mmm-ratp) |[closingin](https://gitlab.com/closingin) |Display next passing times and traffic information from the RATP for Metros, RERs, and Tramways of Paris, France. Fully featured. |
|[MMM-ResRobot](https://github.com/Alvinger/MMM-ResRobot) |Alvinger |Public transport information for Sweden. |
|[MMM-RMV](https://github.com/Com-Lum/MMM-RMV) |Com-Lum |Rhein-Main local transport system (RMV) - Departure Monitor. |
|[MMM-RNV](https://github.com/jalibu/MMM-RNV) |jalibu & KristjanESPERANTO |A departure monitor for stations within the Rhein-Neckar-Verkehr (RNV) public traffic network. |
|[MMM-RNV](https://github.com/jupadin/MMM-RNV) |[jupadin](https://github.com/jupadin) |Departure Monitor for stations in the Rhein-Neckar-Verkehr (RNV) public traffic network. |
|[MMM-RNV](https://github.com/bogenpirat/MMM-RNV) |bogenpirat |Monitor a given station in the RNV traffic network. |
|[MMM-RVV](https://github.com/sebikolon/MMM-RVV) |[sebikolon](https://github.com/sebikolon/MMM-RVV "github.com/sebikolon") |Departure monitor for the RVV (Regensburger Verkehrsverbund) public transport (bus) system (Bavaria/Germany). |
|[MMM-SeawayLockTraffic](https://github.com/ProfKP/MMM-SeawayLockTraffic) |ProfKP |Display order of turn information for ships transiting the St Lawrence Seaway Locks. |
|[MMM-SG-Transport-V2](https://github.com/mosesyong/MMM-SG-Transport-V2) |[mosesyong](https://github.com/mosesyong) |Display bus transport info in Singapore. |
|[MMM-Skyss](https://github.com/PabloDons/MMM-Skyss) |PabloDons |Based on MMM-Ruter, but for the municipality of Hordaland in Norway. |
|[MMM-SL-PublicTransport](https://github.com/ulrichwisser/MMM-SL-PublicTransport) |ulrichwisser |Display public transport in Stockholm in Sweden. Updated to use latest API (mandatory from April 2024)! |
|[MMM-SNCF](https://github.com/tsoonav/MMM-SNCF) |tsoonav |Display upcoming trains between 2 SNCF stations (France). |
|[MMM-SNCF-Station-Board](https://github.com/Kamasoutra/MMM-SNCF-Station-Board) | [Kamasoutra](https://github.com/Kamasoutra) |Displays upcoming SNCF departures and arrivals for a station. No API token required — scrapes ter.sncf.com via FlareSolverr. |
|[MMM-socialbicycles](https://github.com/0lek/MMM-socialbicycles) |0lek |Station monitor for bicycle networks based on the Socialbicycles API/Infrastructure, e.g. Wavelo in Kraków, Poland. |
|[MMM-SpaceMissionTracker](https://github.com/TouaregWarrior/MMM-SpaceMissionTracker/) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays selected spacecraft, elapsed mission time, Earth distance and mission milestones. Distance is calculated from NASA/JPL Horizons Earth-centred geometric position vectors. |
|[MMM-Star-Metro](https://github.com/alexandreLavenant/MMM-Star-Metro) |alexandreLavenant |Display upcoming metros in Rennes (France). |
|[MMM-stib2](https://github.com/bendardenne/MMM-stib2) |bendardenne |STIB waiting times. Re-write of danito's MMM-stib, using the official STIB API and no XML parsing. |
|[MMM-SwissCommute](https://github.com/nixnuex/MMM-SwissCommute) |nixnuex |Display the next departures for your favorite (train) connection in Switzerland (SBB). |
|[MMM-SwissStationboard](https://github.com/vanhoekd/MMM-SwissStationboard) |vanhoekd |Display the next departures in every direction for your favorite trainstation in Switzerland with delay information. |
|[MMM-TakeAndDrive](https://github.com/sejka/MMM-TakeAndDrive) |sejka |Shows nearest scooters/cars/mopeds/bikes to rent in your area. Comes with direction and distance info. |
|[MMM-TamTramBus](https://github.com/FabienBounoir/MMM-TamTramBus) |[FabienBounoir](https://github.com/FabienBounoir) |Montpellier (France) trams and buses (TaM): real-time departures with a picture of the vehicle coming, line disruptions, and saved journeys with the time to leave home. No API key, no dependencies. |
|[MMM-Tankerkoenig](https://github.com/wiesty/MMM-Tankerkoenig) |[wiesty](https://github.com/wiesty) |Display the local gas prices in Germany (Tankstellen-Preise). |
|[MMM-Tesla](https://github.com/mattdy/MMM-Tesla) |mattdy |Display Tesla data from either [TeslaFi](https://teslafi.com) or [Tessie](https://www.tessie.com). |
|[MMM-Tesla3](https://github.com/usncahill/MMM-Tesla3) |usncahill |Display Tesla data directly from Tesla API. Customizable GUI based on [MMM-TeslaMate](https://github.com/denverquane/MMM-Teslamate). |
|[MMM-TeslaMate](https://github.com/denverquane/MMM-Teslamate) |denverquane |Display live Tesla status using the Teslamate self-hosted monitoring system and MQTT Broker. |
|[MMM-TeslaStatus](https://github.com/aduyng/MMM-TeslaStatus) |aduyng |Display my tesla status using data from firebase realtime database. |
|[MMM-TFL-Status](https://github.com/emanuele-albini/MMM-TFL-Status) |emanuele-albini |Status board for TFL (Transport For London) lines including London Tube, Elizabeth line, Tram, DLR, Bus, River Coach. |
|[MMM-ThemeParkWaitTimes](https://github.com/vita10gy/MMM-ThemeParkWaitTimes) |[vita10gy](https://github.com/vita10gy) |Display wait times and upcoming park hours from theme parks including Disney Parks, Universal Studios, SeaWorld, Six Flags, and dozens more. |
|[MMM-TMB](https://github.com/jaumebosch/MMM-TMB) |[jaumebosch](https://github.com/jaumebosch) |Display Barcelona's TMB bus times by line and stop. |
|[mm-tkl-timetable](https://github.com/eerotal/mm-tkl-timetable) |eerotal |Display departures for public transport in Tampere region - Finland. |
|[MMM-TomTomCalculateRouteTraffic](https://github.com/teemoo7/MMM-TomTomCalculateRouteTraffic) |[teemoo7](https://github.com/teemoo7) |Calculate routes with TomTom API (free), and display travel time with traffic delays. |
|[MMM-TomTomTraffic](https://github.com/bendardenne/MMM-TomTomTraffic) |bendardenne |Show a map of a given area with TomTom traffic information. |
|[MMM-TomTomTrafficIncidents](https://github.com/Travelbacon/MMM-TomTomTrafficIncidents) |[travelbacon](https://github.com/Travelbacon) |Shows on a TomTom map of your location the current traffic and actual traffic incidents like crashes and road construction. You can choose if you want traffic delay/jam or traffic speed/flow to be displayed. |
|[MMM-Toulouse-Transports](https://github.com/LoneWanderer-GH/MMM-Toulouse-Transports) |[LoneWanderer-GH](https://github.com/LoneWanderer-GH) |time to the next buses lines for Toulouse (Tisseo). |
|[MMM-TracCar](https://github.com/asimhsidd/MMM-TracCar) |[asimhsidd](https://github.com/asimhsidd) |Track moving objects through Traccar.org APIs on google maps. This is based on a websocket connection to the Traccar.org server over which the locations of all the registered users are received upon any update. Not only the markers are updated but also the map's center & zoom level. All online users have a green icon, rest are red. Error handling is built in too. |
|[MMM-Traffic](https://github.com/saml-dev/MMM-Traffic) |saml-dev |Display commute travel time with current traffic conditions factored in. Can be used for driving, biking, walking, and public transit. |
|[MMM-Trafiklab](https://github.com/damithsj/MMM-Trafiklab) |[damithsj](https://github.com/damithsj) |Shows upcoming bus/tram/train arrivals and/or departures for a given stop in Sweden, using the [Trafiklab Realtime API](https://www.trafiklab.se/api/our-apis/trafiklab-realtime-apis). |
|[MMM-TrainConnections](https://github.com/Bangee44/MMM-TrainConnections) |Bangee44 |Display trains from your favorite departure station to any destination in Europe. |
|[MMM-Trains-Trafikverket](https://github.com/per-garden/MMM-Trains-Trafikverket) |per-garden |Display train departure times for railway stations within Sweden, as supplied by the Swedish Transport Administration (Trafikverket). |
|[MMM-transitfeed](https://github.com/bnitkin/MMM-transitfeed) |[bnitkin](https://github.com/bnitkin) |Upcoming departures for any transit agencies that publishes GTFS. |
|[MMM-TranslinkBrisbane](https://github.com/dekinet/MMM-TranslinkBrisbane) |dekinet |Simple display of train departure times for Brisbane (Australia). |
|[MMM-TrainTimesRTT](https://github.com/tticehurst/MMM-TrainTimesRTT) |[tticehurst](https://github.com/tticehurst) |Displays live train times making use of the [RTT.io](https://api.rtt.io) api. |
|[MMM-TransLoc](https://github.com/OrangeHoopla/MMM-TransLoc) |OrangleHoopla |Display TransLoc locations for a bus stop, used by the Rider App. |
|[MMM-Tronity](https://github.com/robotfishe/MMM-Tronity) |robotfishe |Pull charging and range data from your EV via Tronity Platform. |
|[MMM-Tube-Status](https://github.com/nigel-daniels/MMM-Tube-Status) |nigel-daniels |Simple at-a-glance display of the London Underground system status. See [MMM-TFL-Status](https://github.com/emanuele-albini/MMM-TFL-Status) for more modes (e.g., Elizabeth line, DLR, Buses, Tram, etc.). |
|[MMM-TUZSAZaragoza](https://github.com/hxreborn/MMM-TUZSAZaragoza) |hxreborn |Get estimations for bus stops in the city of Zaragoza (Spain). |
|[MMM-TWMetro](https://github.com/owensy/MMM-TWMetro) |Owensy |Live Tyne and Wear Metro departures for your station, for both platforms, with Nexus service alerts. Uses the public Nexus live map, no API key. Based on MMM-NexusMetroRTI. |
|[MMM-uber](https://github.com/kyle-kelly/MMM-uber) |kyle-kelly |Estimated arrival times for UBER. |
|[MMM-UKLiveBusStopInfo](https://github.com/nwootton/MMM-UKLiveBusStopInfo) |nwootton |Displays LIVE UK information about a specific bus stop and the routes that serve it. |
|[MMM-UKLiveTrainDepartures](https://github.com/XBCreepinJesus/MMM-UKLiveTrainDepartures) |XBCreepinJesus |Show live train departure/arrival times for the UK's National Rail network. |
|[MMM-UKNationalRail](https://github.com/mattdy/MMM-UKNationalRail) |mattdy |Displays LIVE UK National Rail train arrivals & departures from a specified station. |
|[MMM-UKNationalRailDarwin](https://github.com/Tea-4-Two/MMM-UKNationalRailDarwin) |Tea-4-Two |Displays a live train timetable from a specific station updated to support the newest API. |
|[MMM-Vasttrafik-PublicTransport](https://github.com/Xkhi/MMM-Vasttrafik-PublicTransport) |Xkhi |Display public transport operated by Västtrafik for western part of Sweden, including Gothenburg. This version is updated to support multi-filtering and Vasttrafik's API version 4. |
|[MMM-VAG](https://github.com/wiesty/MMM-VAG) |Wiesty |Displays public transport from Nürnberg in Germany. |
|[MMM-Vrr](https://github.com/Klizzy/MMM-Vrr) |Klizzy |Easy configuration module to display bus and train arrivals/departures with different display types for Germany (VRR and more EFA). |
|[MMM-VTA-Live](https://github.com/nigel-daniels/MMM-VTA-Live) |nigel-daniels |Display the live arrival times at a stop on the VTA light rail system. |
|[MMM-vvsDeparture](https://github.com/ms-zone-41/MMM-vvsDeparture) |[ms-zone-41](https://github.com/ms-zone-41) |Display departures for public transport in Stuttgart (Covers VVS Area). |
|[MMM-WaStateFerry](https://github.com/zchadick/MMM-WaStateFerry) |zchadick |Departures, estimated delays and remaining vehicle space for Washington State Ferries (WSF) sailings. |
|[MMM-WeasleyClock](https://github.com/BrianHepler/MMM-WeasleyClock) |[Brian Hepler](https://github.com/BrianHepler) |Displays a clock that shows your family's location via OwnTracks. |
|[MMM-WeConnect](https://github.com/ottopaulsen/MMM-WeConnect) |ottopaulsen |Show status of your pre-ID eGolf or other VW. |
|[MMM-weconnectid](https://github.com/NikolasRupp/MMM-weconnectid) |NikolasRupp |Shows Status of your VW ID Car based on We Connect. |
|[MMM-weconnectid_MQTT](https://github.com/ChrisF1976/MMM-weconnectid_MQTT) |[ChrisF1976](https://github.com/ChrisF1976) |Displays live vehicle data from Volkswagen Group cars (VW, Audi, SEAT, Škoda, Cupra) using the EU Data Act portal as data source. |
|[MMM-WienerLinien](https://github.com/fewieden/MMM-WienerLinien) |fewieden |Display Public Transport timetable of Vienna/Austria. |
|[MMM-WMATA](https://github.com/btoconnor/MMM-WMATA) |[btoconnor](https://github.com/btoconnor) |Display WMATA Bus and Train arrival times. Rewritten version from MMM-DCMetroTimes and MMM-DCMetroTrainTimes. |
|[MMM-yandex-route](https://github.com/DimmanT/MMM-yandex-route) |DimmanT |Displays car routes on the map, using Yandex.Maps API. |
|[MMM-ZAPTEC](https://github.com/PierreGode/MMM-ZAPTEC) |PierreGode |Display ZAPTEC charging API. |

### Utility / IoT / 3rd Party / Integration

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-mmpm](https://github.com/Bee-Mar/MMM-mmpm) |Bee-Mar |Companion module for MMPM to enable hiding/showing of MagicMirror² modules. |
|[MMM-01ZM](https://github.com/rubinho101/MMM-01ZM) |rubinho101 |Display Xiaomi LYWSDCGQ 01ZM Temperature and Humidity sensor values directly AND Nova SDS011 PM Air Quality sensor data. |
|[MMM-Advent](https://github.com/Jopyth/MMM-Advent) |Jopyth |Display a candle burning down towards a specific date (e.g. an advent candle). |
|[MMM-Afvalwijzer](https://github.com/gertperdZA/MMM-Afvalwijzer) |gertperdZA |Display trashcollection days of the Afvalwijzer service in the Netherlands. |
|[MMM-AgileGlance](https://github.com/bdavj/MMM-AgileGlance) |bdavj |Display current and upcoming Octopus Agile electricity prices, with alerts when power is free or unusually expensive. |
|[MMM-AhaAbfuhr](https://github.com/ehrenberg/MMM-AhaAbfuhr) |ehrenberg |Display upcoming collection dates from the official garbage collection of AHA (Zweckverband Abfallwirtschaft Region Hannover/Germany). |
|[MMM-AirbarHelper](https://github.com/ryanzor/MMM-AirbarHelper) |Ryan Cooke |Add touch input to your mirror using a ~$50 USB plug and play sensor. |
|[MMM-AlarmClock](https://github.com/fewieden/MMM-AlarmClock) |fewieden |Alarm Clock Module (touch and non-touch). |
|[MMM-AlphaESS](https://github.com/El-Chloro/MMM-AlphaESS) |El-Chloro |Displays key real-time and daily data from your AlphaESS energy storage system. |
|[MMM-AmbientBrightnessDetection](https://github.com/eric-h-st/MMM-AmbientBrightnessDetection) |[eric-h-st](https://github.com/eric-h-st) |Ambient brightness detection and Auto-Brightness of the mirror modules accordingly. |
|[MMM-AnimatedCountdowns](https://github.com/ElliAndDad/MMM-AnimatedCountdowns) |[ElliAndDad](https://github.com/ElliAndDad) |Display animated countdown timers with celebration effects when your events arrive. |
|[MMM-AnkerSolixMQTT](https://github.com/utzl/MMM-AnkerSolixMQTT) |utzl |Display data from Anker Solix Powerbank 3 battery and Anker Solix Smart Meter. |
|[MMM-AnthropicUsage](https://github.com/Jcurrie314/MMM-AnthropicUsage) |[Jcurrie314](https://github.com/Jcurrie314) |Displays your current Anthropic plan usage. |
|[MMM-Anycubic](https://github.com/balassy/MMM-Anycubic) |[balassy](https://github.com/balassy) |Displays the status of an Anycubic 3D printer. |
|[MMM-AOE2-STATS](https://github.com/FabianNiehaus89/MMM-AOE2-STATS) |Fabian Niehaus |Display Age of Empire stats by player ID. |
|[MMM-ApexCharts](https://github.com/sharmstr/MMM-ApexCharts) |sharmstr |Chart data. Data can be supplied in config or pulled from JSON API. |
|[MMM-API](https://github.com/juzim/MMM-Api) |JuZim |A somewhat RESTful(ish) API. |
|[MMM-AptUpdateNotifier](https://github.com/ctd-mh3/MMM-AptUpdateNotifier) |ctd-mh3 |Provides notification if any apt package updates are available. |
|[MMM-AquareaSmartCloud](https://github.com/martinburheimtingstad/MMM-AquareaSmartCloud) |[martinburheimtingstad](https://github.com/martinburheimtingstad) |This module integrates with Panasonic Aquarea Smart Cloud to display data from your heat pump. |
|[MMM-ArduPort](https://github.com/Dentrax/MMM-ArduPort) |Dentrax |This module provides Arduino serial communication support with Raspberry PI. Arduino sends the sensor's data value to the module using Python. Your next favorite Plug&Play utility module. |
|[MMM-ArlaRandomMeal](https://github.com/dentrass/MMM-ArlaRandomMeal) |dentrass |Shows a random Arla recipe with QR code and cooking time. |
|[MMM-August-Lock](https://github.com/relm923/MMM-August-Lock) |relm923 |This module pulls data (lock and door status) from August Locks connected to the configured account using august-connect. |
|[MMM-AuthenticatedUptimeKuma](https://github.com/totoluto/MMM-AuthenticatedUptimeKuma) |[totoluto](https://github.com/totoluto) |Display monitor data from selfhosted <https://github.com/louislam/uptime-kuma>. Uses token authentication and does not need a public status page like MMM-uptimekuma. There are also more styling options and different values can be displayed. |
|[MMM-BambuLabNotify](https://github.com/LuckyDuckTx/MMM-BambuLabNotify) |[LuckyDuckTx](https://github.com/LuckyDuckTx) |Provides real-time notifications and status updates from your Bambu Lab printer. |
|[MMM-Bambulink](https://github.com/TAGinside/MMM-Bambulink) |[TAGinside](https://github.com/TAGinside) |Provides real-time status updates from your Bambulab printer and AMS. |
|[MMM-Birdfy](https://github.com/hearter20176/MMM-Birdfy) |[hearter20176](https://github.com/hearter20176) |A [MagicMirror²](https://magicmirror.builders/) module that displays bird-detection alerts from your Birdfy smart feeder camera — showing the recorded video clip, a thumbnail, or a live stream whenever a bird is spotted. |
|[MMM-Beestat](https://github.com/vincep5/MMM-Beestat) |vincep5 |Display Ecobee runtime data from beestat.io API. |
|[MMM-Block](https://github.com/BKeyport/MMM-Block) |[BKeyport](https://github.com/BKeyport) |Quick Module to easily move modules up or down for blank space. |
|[MMM-BluetoothDevices](https://github.com/timodejong95/MMM-BluetoothDevices) |[timodejong95](https://github.com/timodejong95) |Connecting Bluetooth devices, currently only Oral-B toothbrushes. |
|[MMM-Blynk](https://github.com/kritch83/MMM-Blynk) |[kritch83](https://github.com/kritch83) |Displays Blynk values (datastreams). Supports multiple devices/pins but only receives data to display... for now. |
|[MMM-BornBeforeDate](https://github.com/justjim1220/MMM-BornBeforeDate) |justjim1220 |Show the date you must be born before to enter premises. |
|[MMM-Bose-Soundtouch](https://github.com/spoturdeal/MMM-Bose-Soundtouch) |Carl |Shows the music that plays on your Soundtouch. |
|[MMM-Buller](https://github.com/da4throux/MMM-Buller) |da4throux |Dynamic compliments leveraging Google Tasks. |
|[MMM-BME280](https://github.com/awitwicki/MMM-BME280) |[awitwicki](https://github.com/awitwicki) |Display temperature, humidity, and pressure readings from BME280 I2C sensor. |
|[MMM-Callmonitor-Current-Call](https://github.com/armybean/MMM-Callmonitor-Current-Call) |armybean |Extension for [MMM-FRITZ-Box-Callmonitor](https://github.com/paviro/MMM-FRITZ-Box-Callmonitor). Displays the currently active call. |
|[camera](https://github.com/Rallymen007/camera) |Rallymen007 |Display a webcamera video feed. |
|[MMM-Chart](https://github.com/uxigene/MMM-Chart) |uxigene |Chart module. This is a simple wrapper for [Chart.js](https://www.chartjs.org). |
|[MMM-chromecast](https://github.com/flo80/MMM-chromecast) |flo80 |Directly cast from the MagicMirror² server to a chromecast. |
|[MMM-CommandToNotification](https://github.com/Tom-Hirschberger/MMM-CommandToNotification) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Calls configurable scripts periodically and send the output as notification(s). |
|[MMM-ComplimentsManager](https://github.com/Kamasoutra/MMM-ComplimentsManager) | [Kamasoutra](https://github.com/Kamasoutra) | Web UI to manage the built-in compliments module directly in config.js. Supports quote/plain text modes, pause (commented out in config), category management, and module settings. |
|[MMM-ComEdPrice](https://github.com/vincep5/MMM-ComEdPrice) |vincep5 |Displays ComEd Hourly Pricing. |
|[MMM-ComEdPricing](https://github.com/skruglov2023/MMM-ComEdPricing) |skruglov2023 |Displays ComEd 5 Minute and Hourly Average, the other repo (MMM-ComEdPrice) has not been updated in a while. |
|[MMM-Config](https://github.com/sdetweil/MMM-Config) |sdetweil |Form based (in browser) configuration for MagicMirror and modules. |
|[MMM-ConfigEditor](https://github.com/Justin-Shultz/MMM-ConfigEditor) |Justin-Shultz |Settings page that edits config.js in place: only changes what you edit, keeps comments, validates before saving, backs up every change, and live-reloads custom.css. |
|[MMM-CountDown](https://github.com/daterrell/MMM-CountDown) |daterrell |Count down to or up from a datetime. |
|[MMM-CountEvents](https://github.com/MMRIZE/MMM-CountEvents) |MMRIZE |Countdown or countup for events. Revamped 2024. |
|[MMM-Crowdsec](https://github.com/meni555/MMM-Crowdsec) |meni555 |CrowdSec dashboard with attacker map, timeline, top countries and attack types. |
|[MMM-Cursor](https://github.com/uxigene/MMM-Cursor) |uxigene |Display cursor when user moves mouse and hide after delay. |
|[MMM-CustomMessage](https://github.com/jpcaldwell30/MMM-CustomMessage) |jpcaldwell30 |Post a message to your mirror either by MagicMirror API post or manual update (entering text onscreen). |
|[MMM-CustomText](https://github.com/dathbe/MMM-CustomText) |dathbe |Display a custom message on your mirror, updatable via notification.  Similar to MMM-CustomMessage, but allows multiple instances. |
|[MMM-CzechPost](https://github.com/richardfous/MMM-CzechPost) |richardfous |Display tracking information for parcels handled by Czech Post. |
|[MMM-D2L](https://github.com/berryerlouis/MMM-D2L) |lberryer |Displays information retreived from a D2L module for Linky. |
|[MMM-Daikin](https://github.com/kymeyer/MMM-daikin) |KyMeyer |Displays information retreived from a Daikin Air Conditioner Unit. |
|[MMM-DaikinAirbase](https://github.com/matt-thurling/MMM-DaikinAirbase) |matt-thurling |Forked from MMM-Daikin to work with Daikin Airbase controllers (wifi air conditioner controllers used in Australia/New Zealand regions). |
|[MMM-DailyMetArt](https://github.com/flightlesstux/MMM-DailyMetArt) |flightlesstux |Displays daily artwork from The Metropolitan Museum of Art's public collection. Transform your mirror into a digital art gallery that showcases masterpieces from one of the world's most prestigious museums. |
|[MMM-DanfossAlly](https://github.com/hannic/MMM-DanfossAlly) |hannic |Displays your Danfoss Ally thermostat data.|
|[MMM-DateCounter](https://github.com/alltopafi/MMM-DateCounter) |alltopafi |Shows either the time remaining to an event, or the time since an event. This module also supports having a supporting image. |
|[MMM-DenHaag-TrashCalendar](https://github.com/cokceken/MMM-DenHaag-TrashCalendar) |cokceken |Display trash collection days in Den Haag / the Netherlands. |
|[MMM-DiscordWatch](https://github.com/Smiche/MMM-DiscordWatch) |smiche |Display messages from discord channels. |
|[MMM-Discourse-notifications](https://github.com/jordy-u/MMM-Discourse-notifications) |jordy-u & OsinixXx |Show user notifications of a site that runs on [Discourse](https://www.discourse.org). |
|[MMM-DockerVisualizer](https://github.com/aaron64/MMM-DockerVisualizer) |aaron64 |See your docker swarm running in real time through docker-swarm-visualizer. |
|[MMM-Domoticz-EnergyFlow](https://github.com/FritsdeGroot/MMM-Domoticz-EnergyFlow) |FritsdeGroot |Animated energy flow (solar, grid, battery, house) configured automatically from the Domoticz Energy Dashboard. Optional MQTT source. |
|[MMM-DoomsdayClock](https://github.com/crimsonclyde/MMM-DoomsdayClock) |CrimsonClyde |Sarcastic way to display the current Doomsday clock. |
|[MMM-DriveImages](https://github.com/Dresch360/MMM-DriveImages) |Dresch360 |Displays images from a Google Drive folder as a slideshow. |
|[MMM-DriveVideos](https://github.com/Dresch360/MMM-DriveVideos) |Dresch360 |Displays and plays videos from a Google Drive folder as a looping video slideshow. |
|[MMM-Dtu](https://github.com/pixxelfriend/MMM-Dtu) |[pixxelfriend](https://github.com/pixxelfriend) |Displays data from your Hoymiles solar inverter collected by AhoiDTU. |
|[MMM-Dyness](https://github.com/mumblebaj/MMM-Dyness) |[mumblebaj](https://github.com/mumblebaj) |Display status data from Dyness Batteries. |
|[MMM-Ecobee](https://github.com/parnic/MMM-Ecobee) |Parnic |Display data from ecobee thermostats and remote sensors. |
|[MMM-edgerouter-throughput](https://github.com/mscharl/MMM-edgerouter-throughput) |Michael Scharl |Show the interface throughput of an Ubiquity EdgeRouter. |
|[MMM-EmbedURL](https://github.com/Tom-Hirschberger/MMM-EmbedURL) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Embed one or multiple websites with there URL. |
|[MMM-EmbedYoutube](https://github.com/nitpum/MMM-EmbedYoutube) |nitpum |Embed youtube video and playlist. |
|[MMM-Emby](https://github.com/LindsayCole/MMM-Emby) |[LindsayCole](https://github.com/LindsayCole) |Display server stats and streams. |
|[MMM-EnergyMonitor](https://github.com/deg0nz/MMM-EnergyMonitor) |deg0nz |Visualizes production and consumption of electrical energy in your home. Is meant to be used with solar energy converters and (optional) energy storage systems. |
|[MMM-EnphaseSolar](https://github.com/matt-thurling/MMM-EnphaseSolar) |matt-thurling |Display live data and cumulative daily totals of energy produced from an Enphase Solar system by reading data from the local Enphase gateway (firmware 7.0+). |
|[MMM-EskomSePush](https://github.com/mumblebaj/MMM-EskomSePush) |[mumblebaj](https://github.com/mumblebaj) |Display loadshedding schedule data for the South African users. |
|[MMM-EUElectricityPrice](https://github.com/late4marshmellow/MMM-EUElectricityPrice) |[late4marshmellow](https://github.com/late4marshmellow) |Display the electricity prices of your region from Nord Pool. |
|[MMM-EvccFlow](https://github.com/MagGyver-Ulm/MMM-EvccFlow) |[MagGyver-Ulm](https://github.com/MagGyver-Ulm) |Displays live solar, grid, home, battery and electric vehicle energy flows from [evcc](https://evcc.io/) with source-colored arrows, battery/vehicle SoC and English/German translations. |
|[MMM-FamilyPresence](https://github.com/ago1776/MMM-FamilyPresence) |ago1776 |Single-row household presence (home/away) from a presence JSON and/or calendar events. No API key. |
|[MMM-FF-process-stats](https://github.com/shin10/MMM-FF-process-stats) |shin10 |Display electron process information. |
|[MMM-FF-StatsJS](https://github.com/shin10/MMM-FF-StatsJS) |shin10 |Inject Ricardo Cabello's ([mrdoob](https://github.com/mrdoob)) [stats.js](https://github.com/mrdoob/stats.js) to display FPS, MS and MEM consumption. |
|[MMM-FilterMonitor](https://github.com/ChrisF1976/MMM-FilterMonitor) |[ChrisF1976](https://github.com/ChrisF1976) |Monitors filter status via Shelly device power consumption. |
|[MMM-FitbitAir](https://github.com/Hkattelu/MMM-FitbitAir) |Hkattelu |Shows last night's sleep from a Google Fitbit Air, or any device that syncs sleep to Google Health, using the Google Health API that replaces the retiring Fitbit Web API. Displays a donut chart of the sleep stages with each stage checked against typical adult ranges. |
|[MMM-flicio](https://github.com/nomis6432/MMM-flicio) |[nomis6432](https://github.com/nomis6432) |Send notifications to other modules with flic.io buttons. |
|[MMM-FortniteStats](https://github.com/yourdawi/MMM-FortniteStats) |[Dawi](https://github.com/yourdawi) |Display Fortnite Stats. |
|[MMM-Fortune](https://github.com/jasonmce/MMM-Fortune) |[JasonMcE](https://github.com/jasonmce) |A fortune cookie for your mirror. |
|[MMM-FrameLight](https://github.com/RaspiManu/MMM-FrameLight) |RaspiManu |Controlling an RGB-LED strip around a smart mirror with or without touch input. It provides features for static background lighting, highly customizable effects on notifications and party lighting. |
|[MMM-FreeBox-Monitor](https://github.com/tataille/MMM-FreeBox-Monitor) |tataille |Display data from your FreeBox v6 server (Revolution) from the french ISP free. |
|[MMM-FRITZ-Box-Callmonitor-py3](https://github.com/drtorchwood/MMM-FRITZ-Box-Callmonitor-py3) |drtorchwood |FRITZ!Box Callmonitor. Display an alert when someone is calling and offers a call history. |
|[MMM-FroelingConnect](https://github.com/eckonator/MMM-FroelingConnect) |[Eckonator](https://github.com/eckonator) |The module builds charts to your FRÖLING pellet boiler based on data from the FRÖLING Connect API. Inspiration and code base comes from [TA2k/ioBroker.froeling](https://github.com/TA2k/ioBroker.froeling). |
|[MMM-fronius](https://github.com/peteyjaym/MMM-fronius) |peteyjaym |Fronius Solar Module. Display data from a Fronius Solar Inverter. |
|[MMM-Fronius2](https://github.com/deg0nz/MMM-Fronius2) |deg0nz |Displays data from a Fronius Solar Inverter, supports auto-off inverters and can be used as a data source for [MMM-EnergyMonitor](https://github.com/deg0nz/MMM-EnergyMonitor). |
|[MMM-FroniusSolar](https://github.com/ChrisF1976/MMM-FroniusSolar) |[ChrisF1976](https://github.com/ChrisF1976) |Visualize solar energy data from a Fronius solar system. It displays energy consumption using one compact gauge. |
|[MMM-FroniusSolar2](https://github.com/ChrisF1976/MMM-FroniusSolar2) |[ChrisF1976](https://github.com/ChrisF1976) |Display energy flows of a Fronius inverter using intuitive gauges and flow lines. |
|[MMM-FroniusSolar3](https://github.com/ChrisF1976/MMM-FroniusSolar3) |[ChrisF1976](https://github.com/ChrisF1976) |Uses also gauges but no flow lines. Module can be adjusted in width and gauges follow it. |
|[MMM-FroniusSolar4](https://github.com/ChrisF1976/MMM-FroniusSolar4) |[ChrisF1976](https://github.com/ChrisF1976) |Similar to #2 but can display energy from a Shelly device as well. |
|[MMM-FroniusSolar5](https://github.com/ChrisF1976/MMM-FroniusSolar5) |[ChrisF1976](https://github.com/ChrisF1976) |Similar to #2 but can monitor and visualize solar energy data from multiple Fronius inverters simultaneously. |
|[MMM-FTP-image](https://github.com/jboucly/MMM-FTP-image) |[jboucly](https://github.com/jboucly) |Displays images from an FTP server with a display delay. |
|[MMM-GamepadEvents](https://github.com/victor-paumier/MMM-GamepadEvents) |victor-paumier |Use Gamepad to send event of exec a command. |
|[MMM-GasMonitor](https://github.com/mumblebaj/MMM-GasMonitor) |[mumblebaj](https://github.com/mumblebaj) |Monitor your gas tank level on your mirror. |
|[MMM-GCP](https://github.com/da4throux/MMM-GCP) |da4throux |Track your GCP (Google Cloud Platform) activity. |
|[MMM-GeminiWallpaper](https://github.com/vigc0/MMM-GeminiWallpaper) |[vigc0](https://github.com/vigc0) |Automatically generates unique, photorealistic sports-themed wallpapers using Google Gemini AI (Model 2.5 Flash Image). |
|[MMM-GetShellScript](https://github.com/uphillcheddar/MMM-GetShellScript) |[uphillcheddar](https://github.com/uphillcheddar) |Simple HTTP endpoint to your MagicMirror installation for executing predefined shell scripts. |
|[MMM-Grocy](https://github.com/B0neD0ct0r/MMM-Grocy-Mealplan) |B0neD0ct0r |Shows your meal plan for the week from grocy. |
|[MMM-GlobalPositioner](https://github.com/ChrisF1976/MMM-GlobalPositioner) |[ChrisF1976](https://github.com/ChrisF1976) |Globally reposition other modules on screen via fixed coordinates. |
|[MMM-GmailFeed](https://github.com/shaneapowell/MMM-GmailFeed) |shaneapowell |Show a list of unread gmails. |
|[MMM-GmailNotifier](https://github.com/kurtern84/MMM-GmailNotifier) |[Kurtern84](https://github.com/kurtern84) |Displays the user's Gmail profile picture and name, and checks for unread emails in the inbox. |
|[MMM-go2rtc](https://github.com/Anonym-tsk/MMM-go2rtc) |Anonym-tsk |Viewing IP cameras RTSP stream in real time using WebRTC technology. Depends on go2rtc installed. |
|[MMM-googlemaps](https://github.com/sp4ceman/MMM-googlemaps) |sp4ceman |Displays a google map of an origin and destination. |
|[MMM-GoogleSheets](https://github.com/ryan-d-williams/MMM-GoogleSheets) |[ryan-d-williams](https://github.com/ryan-d-williams) |Display Google Sheets data. Highly customizable. |
|[MMM-gpsd](https://github.com/brentpabst/MMM-gpsd) |[brentpabst](https://github.com/brentpabst) |Display real-time GPS data from GPSD. |
|[MMM-GPIO-Notifications](https://github.com/Tom-Hirschberger/MMM-GPIO-Notifications) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Send notifications based on GPIO events. Can be used as PIR module and with rotary encoders. |
|[MMM-GrafanaChart](https://github.com/MagicMirrorModules/MMM-GrafanaChart) |SvenSommer |Display a diagram generated by Grafana. |
|[MMM-GrafanaGauges](https://github.com/MagicMirrorModules/MMM-GrafanaGauges) |SvenSommer |Display several gauges in a row generated by Grafana. |
|[MMM-GrafanaTrends](https://github.com/hearter20176/MMM-GrafanaTrends) |[hearter20176](https://github.com/hearter20176) |Grafana home-trends dashboard (Home Assistant + InfluxDB) that follows the mirror's day/night theme. |
|[MMM-Growatt](https://github.com/mumblebaj/MMM-Growatt) |[mumblebaj](https://github.com/mumblebaj) |Display data from Growatt Inveter. Support multiple Growatt Inverter types. |
|[MMM-Growatt](https://github.com/dekinet/MMM-Growatt) |dekinet |Simple display for data from a Growatt solar panel inverter. |
|[MMM-Growatt-Stats](https://github.com/mumblebaj/MMM-Growatt-Stats) |[mumblebaj](https://github.com/mumblebaj) |Display status data from Growatt Inveter. Support multiple Growatt Inverter types. Made to work in conjunction with [MMM-Growatt](https://github.com/mumblebaj/MMM-Growatt) or independently. |
|[MMM-HabiticaStats](https://github.com/delightedCrow/MMM-HabiticaStats) |delightedCrow, ArrayOfFrost |Display your an overview of your [Habitica](https://habitica.com) player stats. |
|[MMM-hass](https://github.com/aserramonner/MMM-HASS) |aserramonner |An alternate home-assistant integration. |
|[MMM-HebrewCalendar](https://github.com/neshkoli/MMM-HebrewCalendar) |neshkoli |Hebrew calendar in monthly view. |
|[MMM-HideAll](https://github.com/Snille/MMM-HideAll) |[Snille](https://github.com/Snille) |Hide everything on screen. With a lot of features and customizations. |
|[MMM-HideModulesOnSpotify](https://github.com/htilburgs/MMM-HideModulesOnSpotify)|HTilburgs |This is a small module that can hide one ore more modules when MMM-OnSpotify starts. |
|[MMM-Hive](https://github.com/flick116/MMM-Hive) |flick116 |Displays Hive (British Gas) inside / outside temperature. |
|[MMM-HolidayCountdown](https://github.com/TouaregWarrior/MMM-HolidayCountdown) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays the number of days until a Holiday/Trip. Displays the next 4 trips from a configured list. |
|[MMM-HomeAssistant](https://github.com/ambarusa/MMM-HomeAssistant) |[ambarusa](https://github.com/ambarusa) |Turn your MagicMirror² into a MQTT device with Home Assistant autodiscovery. |
|[MMM-HomeAssistant](https://github.com/zuo000/MMM-HomeAssistant) |[zuo000](https://github.com/zuo000) |HomeAssistant frontend module using HA REST API, including Light, Switch, Sensor. |
|[MMM-HomeAssistant](https://github.com/yourdawi/MMM-HomeAssistant) |[Dawi](https://github.com/yourdawi) |Display information out of HomeAssistant. |
|[MMM-homeassistant-sensors](https://github.com/ledsi/MMM-homeassistant-sensors) |ledsi |Display information from Home Assistant using the home assistant REST API. |
|[MMM-homeassistant-sensors](https://github.com/Snille/MMM-homeassistant-sensors) |[Snille](https://github.com/Snille) |Fork of leinich module. Many new features added. Display information from Home Assistant using the home assistant REST API. |
|[MMM-HomeAssistant-Touch](https://github.com/mathewmeconry/MMM-HomeAssistant-Touch) |[mathewmeconry](https://github.com/mathewmeconry) |Displays information from HomeAssistant via Rest API. Litens for State changes with Websockets. Touch control for Entities. |
|[MMM-HomeAssistantDataProvider](https://github.com/raywo/MMM-HomeAssistantDataProvider) |[raywo](https://github.com/raywo) |Module without display: holds one WebSocket connection to Home Assistant and publishes configured entity states as notifications, so display modules like [MMM-RingGauge](https://github.com/raywo/MMM-RingGauge) can show them without knowing Home Assistant or the token. |
|[MMM-HomeAssistantStatusDashboard](https://github.com/hearter20176/MMM-HomeAssistantStatusDashboard) |[hearter20176](https://github.com/hearter20176) |Shows a real-time status dashboard for Home Assistant entities, with visual alerting for any conditions that require attention. Uses the Home Assistant WebSocket API for near-instant state updates — no polling delay. |
|[MMM-HomeAssistant-WebRTC](https://github.com/Anonym-tsk/MMM-HomeAssistant-WebRTC) |Anonym-tsk |Displays IP camera RTSP stream in real time using WebRTC technology. Depends on HomeAssistant [WebRTC Camera](https://github.com/AlexxIT/WebRTC) component. |
|[MMM-HomeAutomationNotifications](https://github.com/john3300/MMM-HomeAutomationNotifications) |[john3300](https://github.com/john3300) |Displays notifications sent with a simple HTTP POST request. |
|[MMM-HomeConnect](https://github.com/djerik/MMM-HomeConnect) |[djerik](https://github.com/djerik) |Shows status such as remaining program time of your Home Connect appliances. |
|[MMM-HomeConnect2](https://github.com/HeikoGr/MMM-HomeConnect2) |[HeikoGr](https://github.com/HeikoGr) |Shows status such as remaining program time of your Home Connect appliances. Based on djeriks module MMM-HomeConnect, but with headless auth workflow. |
|[MMM-Homematic](https://github.com/Sickboy78/MMM-Homematic) |[Sickboy78](https://github.com/Sickboy78) |Shows values and warnings from HomeMatic smart home components and system variables as text and/or icons. Highly flexible and customizable design. |
|[MMM-Homematic-Rooms](https://github.com/JFWenisch/MMM-Homematic-Rooms) |[JFWenisch](https://github.com/JFWenisch) |Requests device information from the HomeMatic CCU and displays them grouped by the assigned room. |
|[MMM-HomePowerMonitor_forPanasonic](https://github.com/Ryuto-dev/MMM-HomePowerMonitor_forPanasonic) |Ryuto-dev |Displays live solar, grid and home power flow, self-sufficiency ratio and totals from Panasonic energy monitors such as the VBPX274. |
|[MMM-Home-Presence](https://github.com/tomgroenwoldt/MMM-home-presence) |[tomgroenwoldt](https://github.com/tomgroenwoldt) |Monitors reachability of local IP addresses. |
|[MMM-Hoymiles-Wifi](https://github.com/schris88/MMM-Hoymiles-Wifi) |schris88 & evroom |Shows the current PV output of a Wifi enabled HMS Hoymiles inverter. |
|[MMM-HRS-PickupPlan](https://github.com/maan75/MMM-HRS-PickupPlan) |[Martin Andreassen](https://github.com/maan75) |Display upcoming pickup dates for garbage in the Norwegian municipalities of Harstad, Narvik, Evenes, Gratangen, Ibestad, Kvæfjord, Lavangen and Tjeldsund. |
|[mmm-hue-lights](https://github.com/michael5r/mmm-hue-lights) |[michael5r](https://github.com/michael5r) |Display the status of your Philips Hue lights and light groups. Supports multiple view types and modes. |
|[MMM-Hue](https://github.com/MitchSS/MMM-Hue) |MitchSS |Display the status of groups or lights in your Philips Hue setup. |
|[MMM-Hue-Controller](https://github.com/gueguet/MMM-Hue-Controller) |[gueguet](https://github.com/gueguet) |This module allows you to control your Philips Hue lights with simple buttons. |
|[MMM-Hue-Controller-2](https://github.com/jboucly/MMM-Hue-Controller-2) |[jboucly](https://github.com/jboucly) |List your Hue light and allows complete interaction. |
|[MMM-HueControl](https://github.com/DreamyChloe/MMM-HueControl) |DreamyChloe |Control other MagicMirror modules using Philips Hue v2 API. |
|[MMM-HusqvarnaAutomower](https://github.com/ASteinsdoerfer/MMM-HusqvarnaAutomower) |[ASteinsdoerfer](https://github.com/ASteinsdoerfer) |Displays the current status of a Husqvarna Automower. |
|[MMM-Husqvarna-status](https://github.com/jboucly/MMM-Husqvarna-status) |jboucly |Displays the status of your Husqvarna Automower with animations and information from your mower. |
|[MMM-HVIEW-Snapshot](https://github.com/coderpussy/MMM-HVIEW-Snapshot) |[c0d3rpu55y](https://github.com/coderpussy) |Display a snapshot from your H.View security camera. |
|[MMM-ICA](https://github.com/PierreGode/MMM-ICA) |[Pierre Gode](https://github.com/PierreGode) |List information from swedish food grocery ICA. |
|[MMM-iCloudPhotos](https://github.com/msimon360/MMM-iCloudPhotos) |[Mark Simon](https://github.com/msimon360) |Utility module that does a one-way sync of an iCloud Photos album onto your device. |
|[MMM-IconDisplayer](https://github.com/wiedsee/MMM-IconDisplayer) |wiedsee |Show an icon according to a MagicMirror² notification. |
|[MMM-iframes](https://github.com/mathew-fleisch/MMM-iframes) |draxiom |A simple way to cycle through a list of iframe sources. Example shows live video sources from YouTube and other webcam sources. |
|[MMM-iFrame-GSlides](https://github.com/jharttech/MMM-iFrame-GSlides) |jharttech |Add an iFrame of a published Google Slides Presentation. |
|[MMM-iFrame-Ping](https://github.com/AgP42/MMM-iFrame-Ping) |[AgP42](https://github.com/AgP42) |An iFrame module to display any web content to your MagicMirror² (including YouTube, IP cameras, etc.). Several functionalities like auto-refresh, Ping the URL before to display it and last update time display. See also [MMM-SmartWebDisplay](https://forum.magicmirror.builders/topic/9750/mmm-smartwebdisplay-display-web-contents-including-youtube-on-your-mm). |
|[MMM-IntelliCenter](https://github.com/parnic/MMM-IntelliCenter) |Parnic |Read data from and allow control of a Pentair IntelliCenter pool system. |
|[MMM-IntelligentOctopus](https://github.com/ianmccon/MMM-IntelligentOctopus) |ianmccon |Displays energy usage history for your Octopus Energy account. For use if you are on the Intelligent Octopus tarrif. Based on MMM-OctoMon. |
|[internet-monitor](https://github.com/BrianHepler/internet-monitor) |BrianHepler |Display internet statistics such as strength and speed information. |
|[MMM-IOTStatus](https://github.com/aduyng/MMM-IOTStatus) |aduyng |Show my Smartthings Home automation device status using firebase realtime database. |
|[MMM-ioBroker](https://github.com/ioBroker/MMM-ioBroker) |Bluefox |Display ioBroker values. |
|[MMM-ip](https://github.com/fewieden/MMM-ip) |fewieden |Display IPv4/IPv6 Network Address. |
|[MMM-IPCam](https://github.com/RedNax67/MMM-IPCam) |RedNax67 |Display ipcam feed. |
|[MMM-ISY](https://github.com/shbatm/MMM-ISY) |shbatm |Display status of lights and variables on a floor plan connected to an ISY-994i Device. |
|[MMM-IT8951](https://github.com/seb-ma/MMM-IT8951) |seb-ma |This module communicates with a IT8951 card to display MagicMirror² on a e-ink screen using IT8951 drivers. |
|[MMM-json](https://github.com/DanielHabenicht/MMM-json) |danielhabenicht |Display data from any JSON source. |
|[MMM-JsonValue](https://github.com/c-klinger/MMM-JsonValue) |c-klinger |Display data from any Web/REST API that return JSON. |
|[MMM-JSONStatusChecker](https://github.com/shbatm/MMM-JSONStatusChecker) |shbatm |Display a True/False status from any JSON source (e.g. VPN Connected/Disconnected). |
|[MMM-Jeedom](https://github.com/tttooommm56/MMM-Jeedom) |tttooommm56 |Display values from Home automation software [JEEDOM](https://www.jeedom.com). |
|[MMM-jitsi](https://github.com/nomis6432/MMM-jitsi) |[nomis6432](https://github.com/nomis6432) |Jitsi meet IFrame integration. |
|[MMM-JsonGraph](https://github.com/timdows/MMM-JsonGraph) |Timdows |Creates a SVG bar chart based on a list gathered from a JSON request. |
|[MMM-JsonTable](https://github.com/timdows/MMM-JsonTable) |Timdows |Creates a table filled by a list gathered from a JSON request, and puts all variables of the object in its own table column. |
|[MMM-KeyBindings](https://github.com/shbatm/MMM-KeyBindings) |shbatm & KristjanESPERANTO |Getting Bluetooth remote control and keyboard inputs. |
|[MMM-Keyboard](https://github.com/lavolp3/MMM-Keyboard) |lavolp3 |Creates a virtual keyboard to be used to send commands or text to other modules. |
|[MMM-Keypress](https://github.com/ItsMeBrille/MMM-Keypress) |[ItsMeBrille](https://github.com/ItsMeBrille) |Sending notifications to other modules based on keys pressed. |
|[KeyDisplayed](https://github.com/l0b5ter/KeyDisplayed) |MJØD |Use the keyboard to open and close a popupwindow in the MagicMirror². Like lets say using the "q" key will open a popupwindow on MagicMirror's webpage. Using the iFrame to display web content. |
|[MMM-KitchenTimer](https://github.com/bwente/MMM-KitchenTimer) |[bwente](https://github.com/bwente) |A responsive, touch-friendly countdown timer with quick presets, pause/resume controls, reliable background timing, and a notification API. |
|[MMM-LCDControl](https://github.com/Txukie/MMM-LCDControl) |Txukie |Turns on or off a device connected to GPIO (in my case, an LCD screen) based on the input of a PIR device. Integrates nicely with MMM-Assistant (for voice control) and MMM-TelegramBot (for Telegram control). |
|[MMM-LeanRSS](https://github.com/th3pajay/MMM-LeanRSS) |th3pajay |Lightweight RSS module. |
|[MMM-LEDStripControl](https://github.com/Tom-Hirschberger/MMM-LEDStripControl) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Control the color (and pong game parameters) of led strips via MQTT. |
|[MMM-Linky](https://github.com/2hdlockness/MMM-Linky) |[2hdlockness](https://github.com/2hdlockness) |A module to retrieve and display Linky consumption data using CONSO API. Intended for French users.|
|[MMM-LINQConnectCalendar](https://github.com/dathbe/MMM-LINQConnectCalendar) |[dathbe](https://github.com/dathbe) |A module to display school calendars provided by LINQConnect.|
|[MMM-LittleBockFermentationLog](https://github.com/SBrendan/MMM-LittleBockFermentationLog) |[SBrendan](https://github.com/SBrendan) |🍺 Display beer fermentation log from [LittleBock](https://www.littlebock.fr) API. |
|[MMM-Live-Stream-TV](https://github.com/mcintyrehh/MMM-Live-Stream-TV) |[mcintyrehh](https://github.com/mcintyrehh) |Display HLS live feeds with Arduino powered channel changing. |
|[MMM-LKY-TIC](https://github.com/djey47/MMM-LKY-TIC) |djey47 |Display info about home power supply - FRANCE TELEINFO ENEDIS. |
|[MMM-LLM-Summary](https://github.com/garethsprice/MMM-LLM-Summary) |[garethsprice](https://github.com/garethsprice) |Uses an LLM to summarize other dashboard modules. Supports OpenAI, Anthropic, and any OpenAI-compatible API (Ollama, LM Studio). Features smart change detection, diff-based prompts, quiet hours, and adaptive polling. |
|[MMM-Local-Starlink-Status-Graph](https://github.com/jboucly/MMM-Local-Starlink-Status-Graph) |[jboucly](https://github.com/jboucly) |Displays your local connection of your starlink in a graph. |
|[MMM-Loxone](https://github.com/lucienkerl/MMM-Loxone) |lucienkerl |MMM-Loxone connects to your Loxone Miniserver and lets it communicate to your MagicMirror². |
|[MMM-Lyrion2](https://github.com/barnosch/MMM-Lyrion2) |barnosch |Shows the current song and player from your Lyrion Music / Logitech Media / LMS Server. |
|[MMM-MacAddressScan](https://github.com/doctorfree/MMM-MacAddressScan) |doctorfree |Determine the status of devices on the network based on their MAC address. It can also look up devices by IP addresses or hostnames. This module is an enhanced clone of the excellent MMM-NetworkScanner module by [Ian Perrin](https://github.com/ianperrin). |
|[MMM-MagicHexClock](https://github.com/Lavve/MMM-MagicHexClock) |Lavve |Shows a clock in cool hexadecimal colors. |
|[MMM-MagicDraw](https://github.com/ivlovric/MMM-MagicDraw) |Ivica Lovric |Drawing board for MagicMirror with touch interactive UI interface. |
|[MMM-MailMessage](https://github.com/Unclearogre/MMM-MailMessage) |[Uncle Roger](https://github.com/Unclearogre) |Send messages to be displayed on your MagicMirror via e-mail. |
|[MMM-Mashie-Skolmat](https://github.com/Alvinger/MMM-Mashie-Skolmat) |Alvinger |Show school lunch menus from Mashie.com. (based on MMM-Skolmaten with different source for menus). |
|[MMM-Mattermost](https://github.com/O5ten/MMM-Mattermost) |O5ten |Show specific messages from mattermost chat. (Similar to MMM-SlackAnnouncements, but not bound to a specific channel). |
|[MMM-max](https://github.com/mirko3000/MMM-max) |mirko3000 |Displays the status of you MAX! radiator thermostats via the MAX! cube gateway. |
|[MMM-MCHF-Haven](https://github.com/FoggEyez/MMM-MCHF-Haven) |[FoggEyez](https://github.com/FoggEyez) |HTTPS response history with optional private network snapshots. Public preview. |
|[MMM-MCHF-Vigil](https://github.com/FoggEyez/MMM-MCHF-Vigil) |[FoggEyez](https://github.com/FoggEyez) |Local mirror health with optional external system checks. Public preview. |
|[MMM-MealViewer](https://github.com/ElliAndDad/MMM-MealViewer) |ElliAndDad |Displays school breakfast and lunch menus from MealViewer. |
|[MMM-MensaMax](https://github.com/fuerst/MMM-MensaMax) |[fuerst](https://github.com/fuerst) |Show the menu of german school lunch service provider MensaMax. |
|[MMM-MessageCenter](https://github.com/bwente/MMM-MessageCenter) |[bwente](https://github.com/bwente) |A centralized notification inbox that normalizes, prioritizes, and displays messages from MagicMirror modules, REST webhooks, MQTT, Home Assistant, and local services. |
|[MMM-MHZ19](https://github.com/awitwicki/MMM-MHZ19) |[awitwicki](https://github.com/awitwicki) |Display CO2 readings from MH-Z19 sensor. |
|[MMM-SCD-30](https://github.com/Yours3lf/MMM-SCD-30) |[Yours3lf](https://github.com/Yours3lf) |Display CO2 readings from SCD-30 sensor. |
|[MMM-MieleAtHome](https://github.com/SAR71/MMM-MieleAtHome) |ViDiBi |Displays the status of you Miele@Home Devices. |
|[MMM-MinecraftServer](https://github.com/ItsMeBrille/MMm-MinecraftServer) |[ItsMeBrille](https://github.com/ItsMeBrille) |Display Minecraft server status and shows list of active players. |
|[MMM-ModInstall](https://gitlab.com/khassel/MMM-ModInstall) |[karsten13](https://gitlab.com/karsten13) |Simplifies module installation in MagicMirror. |
|[MMM-Modulebar](https://github.com/Snille/MMM-Modulebar) |[Snille](https://github.com/Snille) |Add touch buttons for showing/hiding other modules. |
|[MMM-ModuleHandler](https://github.com/ahmedwab/MMM-ModuleHandler) |[ahmedwab](https://github.com/ahmedwab) |An application that adds and removes any desired modules found on this website. |
|[MMM-ModulesGroupsRotation](https://github.com/mezderman/MMM-ModulesGroupsRotation) |[mezderman](https://github.com/mezderman) |Group modules and toggle their visibility over time. |
|[MMM-ModuleUpdateNotifier](https://github.com/ctd-mh3/MMM-ModuleUpdateNotifier) |ctd-mh3 |Provides notification if any module updates are available. Note: There is already a module (https://docs.magicmirror.builders/modules/updatenotification.html) for this functionality, which is included in the MagicMirror core. |
|[MMM-moonraker](https://github.com/btastic/MMM-moonraker) |btastic |Moonraker API integration for Klipper powered 3D printers. |
|[MMM-MortgageCountdown](https://github.com/TouaregWarrior/MMM-MortgageCountdown) |[TouaregWarrior](https://github.com/TouaregWarrior) |Tracks the number of mortgage payments left. |
|[MMM-MotionDisplay](https://github.com/pjestico/MMM-MotionDisplay) |pjestico |Display motion detected by your security camera. |
|[MMM-Motion-Camera](https://github.com/yusinv/MMM-Motion-Camera) |yusinv |Show video from motion camera feed. |
|[MMM-MPlayer](https://github.com/evroom/MMM-MPlayer) |evroom |Uses MPlayer to display various video files and RTSP streams. |
|[MMM-NowPlayingOnSpotify](https://github.com/raywo/MMM-NowPlayingOnSpotify) |raywo |Display the song you are currently listening to on Spotify. |
|[MMM-NowPlayingOnVolumio](https://github.com/rkorell/MMM-NowPlayingOnVolumio) |[Dr. Ralf Korell](https://github.com/rkorell/) |Display the song you are currently Playing on your Volumio. |
|[MMM-qnapDownloadStation](https://github.com/flick116/MMM-qnapDownloadStation) |flick116 |Displays downloads from Download Station running on a QNAP NAS. |
|[MMM-MQTTbridge](https://github.com/Tom-Hirschberger/MMM-MQTTbridge) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |A powerful module that subscribes to MQTT broker and read/send MQTT messages and MM Notifications with a lot of individual setup/rules. Allows you to integrate MM into smart home like Home Assistant. Powerful automation with structured Noti and MQTT dictionaries rules (e.g. one mqtt message could trigger many predefined noti, and one mm-noti could trigger different predefined mqtt messages). |
|[MMM-MQTT](https://github.com/ottopaulsen/MMM-MQTT) |ottopaulsen |Subscribe topics from MQTT message queues, and displays the payload values in a table, with configurable labels. |
|[MMM-MQTT](https://github.com/jupadin/MMM-MQTT) |[jupadin](https://github.com/jupadin) |Display received MQTT messages from a MQTT-Broker. |
|[MMM-MQTTbind](https://github.com/janm84/MMM-MQTTbind) |Janm84 |Subscribe to MQTT topics and forward the payload (as it is) as notification and vice versa. Features QoS, Clean Session, Retained Messages and Shortcuts. |
|[MMM-MQTT-Publisher](https://github.com/cybex-dev/MMM-MQTT-Publisher) |cybex-dev |Publishe notifications with any payload (messages, values, etc) sent via received by `sendNotification()` method to specified topics on MQTT Broker(s). |
|[MMM-MQTTfloorplan](https://github.com/DMailMan/MMM-MQTTfloorplan) |DMailMan |Subscribe to topics from MQTT message queues, and display the sensor results on a floor plan of your house. |
|[MMM-MQTTScreenOnOff](https://github.com/olexs/MMM-MQTTScreenOnOff) |olexs |Allows you to control the mirror screen on/off state using MQTT messages, for example from a smart home motion sensor via Zigbee2MQTT or any other MQTT-compatible source. |
|[MMM-MotionDetector](https://github.com/rejas/MMM-MotionDetector) |rejas |Camera based motion detector that turns of your display after a while, updated fork of alexyaks version. |
|[MMM-MusicOnDemand](https://github.com/ptrk95/MMM-MusicOnDemand) |Ptrk95 |Play music with deezer on a browser in the background. |
|[MMM-mycroft-bridge](https://github.com/oenstrom/MMM-mycroft-bridge) |oenstrom |Connecting your mirror to the Mycroft messagebus. |
|[MMM-MyGarbage](https://github.com/htilburgs/MMM-MyGarbage) |HTilburgs |Displays your Custom Garbage Calendar based on a CSV file or ICAL link. |
|[MMM-MyHomeWizard](https://github.com/htilburgs/MMM-MyHomeWizard) |HTilburgs |Displays HomeWizard P1 Meter and/or Water Meter information. |
|[MMM-MyTado](https://github.com/htilburgs/MMM-MyTado) |HTilburgs |Advanced Tado Thermostat module. |
|[MMM-MySystem](https://github.com/htilburgs/MMM-MySystem) |HTilburgs |Show your System Information, like CPU Load, CPU Temp, free Memory, Uptime, IP Addresses and more.
|[MMM-myStrom](https://github.com/ch1ledbe/MMM-myStrom) |Bernie |Monitoring [myStrom](https://mystrom.ch/) smart home devices (Switch, Bulb, PIR). |
|[MMM-MysqlData](https://github.com/tabsl/MMM-MySQLData) |tabsl |Connect to a MySQL database, run a select query (one value) and display the result. |
|[MMM-MysqlQuery](https://github.com/ralberth/MMM-MysqlQuery) |ralberth |Run a SQL SELECT against a MySQL database and display the results in an HTML table. |
|[MMM-MyWastePickup](https://github.com/jclarke0000/MMM-MyWastePickup) |Jeff Clarke |Displays your schedule for Toronto curb-side waste collection. |
|[MMM-MyStudyLife](https://github.com/ethanpartida/MMM-MyStudyLife) |Ethan Partida |Displays upcoming classes, tasks and exams from the [My Study Life](https://www.mystudylife.com) app and website. |
|[MMM-MyWordsRandomed](https://github.com/framboise-pi/MMM-MyWordsRandomed) |[framboise-pi](https://github.com/framboise-pi) |Display sentences built with randomed words. |
|[MMM-NatureRemo](https://github.com/mtatsuma/MMM-NatureRemo) |[mtatsuma](https://github.com/mtatsuma) |Displays sensor data collected by [Nature Remo](https://en.nature.global) devices. |
|[MMM-NearCompliments](https://github.com/semox/MMM-NearCompliments) |semox |Uses HC-SR04 sensors to measure distance and display compliments if USER_PRESENCE is detected by MMM-PIR-Sensor and user is near the MagicMirror². |
|[MMM-neoomAPI](https://github.com/MartinLoidolt/MMM-neoomAPI) |[Martin Loidolt](https://github.com/MartinLoidolt) |Display your photovoltaic statistics from neoom. |
|[mmm-nest-cameras](https://github.com/michael5r/mmm-nest-cameras) |[michael5r](https://github.com/michael5r) |Displays your [Nest](https://www.nest.com) cameras on your MagicMirror² and gives you the option to show either live streams or constantly-updated snapshots. |
|[mmm-nest-status](https://github.com/michael5r/mmm-nest-status) |[michael5r](https://github.com/michael5r) |Displays both your [Nest](https://www.nest.com) thermostats and protect smoke detectors. Supports multiple designs & sizes. |
|[MMM-Nest-Camera-WebRTC](https://github.com/brandaorafael/MMM-Nest-Camera-WebRTC) |[brandaorafael](https://github.com/brandaorafael) |Display a live WebRTC stream from a Google Nest camera via the Device Access API. Includes an audio frequency visualizer synced to the camera audio. |
|[MMM-Netatmo-Presence](https://github.com/AgP42/MMM-Netatmo-Presence) |[AgP42](https://github.com/AgP42) |Display live snapshot of Netatmo Presence and Welcome cameras and an events timeline of all your Netatmo Presence cameras. |
|[MMM-NetworkScanner](https://github.com/ms-zone-41/MMM-NetworkScanner) |[ms-zone-41](https://github.com/ms-zone-41) |Display the status of devices on the network based on their MAC address with nice columnview. |
|[MMM-NewsFeedTicker](https://github.com/justjim1220/MMM-NewsFeedTicker) |justjim1220 |Mod of the default newsfeed module - shows the logo and scrolls the headlines and brief description across the screen like those seen on the news channels. |
|[next-train-transilien](https://github.com/trizome/next-train-transilien) |[trizome](https://github.com/trizome) |Next trains / RER transilien (SNCF) Ile-de-France from a station. |
|[MMM-Notification-To-Command](https://github.com/Tom-Hirschberger/MMM-Notification-To-Command) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Run shell commands based on notifications and use the name and/or payload of the notification as arguments (optional). |
|[MMM-NowPlaying](https://github.com/johnster000/MMM-NowPlaying) |johnster000 |Shows what's currently playing on your Google Nest / Chromecast speakers. It discovers speakers automatically on your local network and displays album art, song title, artist, and the speaker name — with play/pause/skip controls right on the mirror. |
|[MMM-ObjectBlocks](https://github.com/jimmykh/MMM-ObjectBlocks) |jimmykh |Talk to Arduino two-way via web-socket and ObjectBlocks platform. |
|[octomirror-module](https://github.com/shbatm/octomirror-module) |shbatm |View & Control an OctoPrint 3d Printer Server Instance. |
|[MMM-OctoMon](https://github.com/christopherpthomas/MMM-OctoMon) |ChrisThomas |Displays energy usage history for your Octopus Energy account. |
|[MMM-OctoGo](https://github.com/TouaregWarrior/MMM-OctoGo) |[TouaregWarrior](https://github.com/TouaregWarrior) |A highly modified version of Chris Thomas (christopherpthomas)'s Octopus Energy module. This version has added functionality to support the Octopus Go import, Solar Export and Fixed Gas Tariffs. |
|[MMM-octoprint](https://github.com/btastic/MMM-octoprint) |[btastic](https://github.com/btastic) |Octoprint API integration. |
|[MMM-OllamaHostMonitor](https://github.com/coreycaverly/MMM-OllamaHostMonitor) |[Corey Caverly](https://github.com/coreycaverly) |Displays the live health of the host running your local LLMs — GPU utilization & power, unified memory, [Ollama](https://ollama.com/) resident models + VRAM, and [Hermes](https://github.com/NousResearch/hermes-agent) process status. |
|[MMM-Online-State](https://github.com/Legion2/MMM-Online-State) |Legion2 |Displays the network connection availability of the browser. |
|[MMM-OneTracker](https://github.com/seeshaughnessy/MMM-OneTracker) |seeshaughnessy |Use OneTracker app to deliveries/packages by forwarding from any email address. |
|[MMM-OnSpotify](https://github.com/Fabrizz/MMM-OnSpotify) |[Fabrizz](https://github.com/Fabrizz) |Highly customizable module that displays what you are listening to in Spotify. Works with [MMM-LiveLyrics](https://github.com/Fabrizz/MMM-LiveLyrics) and allows theming other modules! |
|[MMM-openhabfloorplan](https://github.com/paphko/mmm-openhabfloorplan) |paphko |Show lights and window states on a floorplan of an openhab server. |
|[MMM-OpenHAB-Items](https://github.com/hggh/MMM-OpenHAB-Items) |hggh |Show OpenHAB Items (label, values) in a list. Also supports touchscreen to toggle Switches or use RollerShutter items. |
|[MMM-openhabQuickWatch](https://github.com/codingis-life/MMM-openhabQuickWatch) |codingis-life |Display item states from openhab. |
|[MMM-openHAB-Floorplan](https://github.com/Michdo93/MMM-openHAB-Floorplan) |[Michdo93](https://github.com/Michdo93) |Floor plan with live [openHAB](https://www.openhab.org/) 4/5 states via Server-Sent Events: lights glow, open windows and doors turn red, values appear per room; tap a light to switch it. Modernized successor of MMM-openhabfloorplan. |
|[MMM-openHAB-Items](https://github.com/Michdo93/MMM-openHAB-Items) |[Michdo93](https://github.com/Michdo93) |Show and control [openHAB](https://www.openhab.org/) 4/5 items with real-time updates and token authentication: switches, dimmers, color lights, rollershutters and players by touch, values in their openHAB format. Modernized successor of MMM-OpenHAB-Items. |
|[MMM-openHAB-QuickWatch](https://github.com/Michdo93/MMM-openHAB-QuickWatch) |[Michdo93](https://github.com/Michdo93) |Show only what needs attention in [openHAB](https://www.openhab.org/) 4/5 (open windows, oven still on, CO₂ too high) with conditions, groups and real-time updates; stays calm when all is fine. Modernized successor of MMM-openhabQuickWatch. |
|[MMM-openHAB-Remote](https://github.com/Michdo93/MMM-openHAB-Remote) |[Michdo93](https://github.com/Michdo93) |Let [openHAB](https://www.openhab.org/) 4/5 control the mirror (display on/off e.g. by presence, pages, messages, brightness, reload); the mirror reports online state and last touch back to openHAB. |
|[MMM-OpenTherm](https://github.com/RedNax67/MMM-OpenTherm) |RedNax67 |Display information from your OpenTherm gateway. |
|[MMM-ovos-wakeword](https://github.com/smartgic/MMM-ovos-wakeword) |[Smart'Gic](https://github.com/smartgic) |When a Mycroft AI wake word is detected, an image is displayed and when the recording is done the image disappears. |
|[MMM-Packages](https://github.com/AliceNewsum/MMM-Packages) |AliceNewsum |Scans IMAP email accounts for shipping notifications from carriers like Amazon, UPS, FedEx, and USPS. Automatically detects carrier and delivery status (Shipped, Out for Delivery, Delivered) with item name extraction and deduplication. |
|[MMM-PackageAlert](https://github.com/hearter20176/MMM-PackageAlert) |[hearter20176](https://github.com/hearter20176) |Front-door package banner with carrier icons, driven by Home Assistant (Nest via Google Home + carrier emails). |
|[MMM-Packstation](https://github.com/barnosch/MMM-Packstation) |barnosch |Shows free German DHL Packstation compartments (S/M/L/XL). |
|[MMM-PageReader](https://github.com/dgburr/MMM-PageReader) |dgburr |Loads a website and highlights each sentence in turn (timer or event-driven). |
|[MMM-Parcel](https://github.com/martinkooij/MMM-Parcel) |martinkooij |Glance over your parcel deliveries on your mirror, track your shipments. >700 couriers supported (Integrating via Tracktry.com (free) or AfterShip.com (paid & legacy free)). Various layout options depending on your need. With auto translate feature to your language. |
|[MMM-ParticleStatus](https://github.com/NickEngmann/MMM-ParticleStatus) |[NickEngmann & yummypasta](https://github.com/NickEngmann) |Display Particle.io device data. |
|[MMM-PDFSlideshow](https://github.com/ChrisF1976/MMM-PDFSlideshow) |[ChrisF1976](https://github.com/ChrisF1976) |Displays PDF documents as a slideshow. |
|[MMM-PC-Stats](https://github.com/mykle1/MMM-PC-Stats) |mykle1 |Get system stats from a PC board. Supports multiple core CPU's. |
|[MMM-Peloton](https://github.com/chicohernando/MMM-Peloton) |[chicohernando](https://github.com/chicohernando) |This will show you your Peloton information to keep you motivated to achieve your goals. |
|[MMM-PhilipsHue](https://github.com/mumblebaj/MMM-PhilipsHue) |[mumblebaj](https://github.com/mumblebaj) |Grab the status of your lights from your Hue Bridge with some updated features to display status of lights or groups. |
|[MMM-Plenticore](https://github.com/eckonator/MMM-Plenticore) |[eckonator](https://github.com/eckonator) |The module connects to the API of the KOSTAL Plenticore inverter and reads the current data and brings it to the output. |
|[phone-notification-mirror](https://github.com/ronny3050/phone-notification-mirror) |ronny3050 |Displays and alerts mirror users on new phone notifications. |
|[MMM-Pins](https://github.com/ptrbld/mmm-pins) |PtrBld |Triggers any specified rpi pins with different trigger notifications. All messages will be registered with the MMM-Remote Module automatically. It can also play sounds using MMM-Sounds module when a pin is toggled. |
|[MMM-pihole-stats](https://github.com/sheyabernstein/MMM-pihole-stats) |SheyaBernstein |Display stats from Pi-Hole DNS ad blocking. |
|[MMM-PimaticFloorplan](https://github.com/marcelwinh/MMM-PimaticFloorplan) |marcelwinh |Show lights and window states on a floorplan given from a pimatic server. |
|[MMM-Pinfo](https://github.com/SalekurPolas/MMM-Pinfo) |[Salekur Rahaman](https://github.com/SalekurPolas) |Informational module to display mirror information like Raspberry Pi model, unique serial number, network information, IPv4, IPv6, MAC address, OS information, CPU information, and more. |
|[MMM-ping](https://github.com/fewieden/MMM-ping) |fewieden |Display status from website/ip's. |
|[MMM-PingTime](https://github.com/Protonosgit/MMM-PingTime) |Protonos |Show the ping time based on a websocket connection. |
|[MMM-PiTemp](https://github.com/ckoutavas/MMM-PiTemp) |ckoutavas |MMM-PiTemp works in conjunction with MagicMirror² and tells you the temperature of your raspberry pi's CPU. If the temperature is ever greater than 85 degrees then the pi shuts down. |
|[MMM-Plantower](https://github.com/gimdh/MMM-Plantower) |[gimdh](https://github.com/gimdh) |Displays air quality readings from Plantower PMSx003 series sensors. |
|[MMM-portscan](https://github.com/Wanztwurst/MMM-portscan) |Wanztwurst |Track the status of your services with opened/closed ports. |
|[MMM-PostDelivery-Norway](https://github.com/reidarw/MMM-PostDelivery-Norway) |[reidarw](https://github.com/reidarw) |Show the next post delivery day for your zip code in Norway. |
|[MMM-Postnord](https://github.com/bureus/MMM-Postnord) |bureus |Automatically track and trace PostNords letters, parcels and pallets with your phone number or email. |
|[MMM-PresenceScreenControl](https://github.com/rkorell/MMM-PresenceScreenControl) |[Dr. Ralf Korell](https://github.com/rkorell/) |Combined Presence Detection: MQTT and PIR sensor in parallel. |
|[MMM-Powerwall](https://github.com/MikeBishop/MMM-Powerwall) |MikeBishop |Display status of Tesla Powerwall & Tesla vehicle charging. |
|[PiDisplaySleep](https://github.com/RpDp-git/PiDisplaySleep) |RpDp-git |A python script that puts your display to sleep, if your smartphone/smartwatch is not connected to the WiFi network. |
|[MMM-PrometheusAlerts](https://github.com/spydersoft-consulting/MMM-PrometheusAlerts) |[SpyderSoft Consulting](https://github.com/spydersoft-consulting) |Display Prometheus Alerts. |
|[MMM-Property-Managed](https://github.com/stewartmckee/MMM-Property-managed) |Property Managed |Integrates with landlord management site Property Managed to display upcoming actions. |
|[MMM-Profilepicture](https://github.com/Snille/MMM-Profilepicture) |[Snille](https://github.com/Snille) |Adding a background picture to the current profile. |
|[MMM-Puck](https://github.com/themox/MMM-Puck)|themox |Basic [Puck.js](https://www.puck-js.com/) bluetooth button integration with your mirror.|
|[MMM-PushBulletNotifications](https://github.com/basknol/MMM-PushBulletNotifications) |basknol |Display notifications from phone and PC and control your mirror using Pushbullet (API). |
|[MMM-PVForecast](https://github.com/ChrisF1976/MMM-PVForecast) |[ChrisF1976](https://github.com/ChrisF1976) |Displays PV forecasts, actual production, battery state and forecast comparison using Solcast, Forecast.Solar and Fronius GEN24 data. |
|[MMM-PVoutput](https://github.com/mw46d/MMM-PVoutput) |mw46d |Display Solar PV generation and consumption data based on pvoutput.org API.|
|[MMM-QBittorrent](https://github.com/th3pajay/MMM-QBittorrent) |th3pajay |Display QBittorrent overall and per torrent progress and transfer details. |
|[MMM-QRCode](https://github.com/uxigene/MMM-QRCode) |uxigene |Show QR code of encoded text. |
|[MMM-QR-Remote-Link](https://github.com/JasonVonKrueger/MMM-QR-Remote-Link) |Roger Poore |Display a QR code with a link to a local module. |
|[MMM-Radarr](https://github.com/gravitykillseverything/MMM-Radarr) |gravitykillseverything |Displays recent downloads and upcoming monitored movies from Radarr. |
|[MMM-RadarPresence](https://github.com/Harishcchadichal/MMM-RadarPresence) |[Harish](https://github.com/Harishcchadichal) & Nikhil |Uses a radar sensor to detect presence and control your MagicMirror's display accordingly. |
|[MMM-RouterClients](https://github.com/buxxi/MMM-RouterClients) |buxxi |Displays a list of clients connected to your router. |
|[MMM-RPI-LED](https://github.com/idoodler/MMM-RPI-LED) |idoodler |Control the built in LEDs of your Raspberry Pi. |
|[MMM-RSS-FEED](https://github.com/maxenxe/MMM-RSS-FEED) |maxenxe |Display any RSS feed. |
|[MMM-RTSPStream](https://github.com/shbatm/MMM-RTSPStream) |shbatm & KristjanESPERANTO |Show RTSP video stream(s) from one or more security cameras. |
|[MMM-RTSPtoWeb](https://github.com/shbatm/MMM-RTSPtoWeb) |shbatm |Viewing IP cameras RTSP stream in real time using WebRTC technology. |
|[MMM-RemoteCompliments](https://github.com/mitchelltmarino/MMM-RemoteCompliments) |mitchelltmarino |Provides seamless integration with Google Drive™ to display compliments and images from Drive. |
|[MMM-RemoteYoutube](https://github.com/DreamyChloe/MMM-RemoteYoutube) |DreamyChloe |Allows you to play YouTube videos and playlists using notifications. |
|[MMM-REnergy](https://github.com/badubada/MMM-REnergy) |badubada |Display current renewable energy statistics for the EU in beautiful panels. |
|[MMM-RepoStats](https://gitlab.com/khassel/MMM-RepoStats) |[karsten13](https://gitlab.com/karsten13) |Shows repository statistics for DockerHub, GitHub and GitLab. |
|[MMM-RepRapFirmware](https://github.com/arirobinson/MMM-RepRapFirmware) |[arirobinson](https://github.com/arirobinson) |Display live info from your 3D printer running [RepRapFirmware](https://github.com/dc42/RepRapFirmware). This firmware is mainly used on [Duet3D control boards (Duet Wifi & Ethernet)](https://www.duet3d.com). |
|[MMM-Rest](https://github.com/dathbe/MMM-Rest) |dathbe |Fetching REST data and display them on the mirror. |
|[MMM-RingAlarm](https://github.com/parnic/MMM-RingAlarm) |Parnic |Display status and allow arming/disarming of a Ring alarm system. |
|[MMM-RingGauge](https://github.com/raywo/MMM-RingGauge) |[raywo](https://github.com/raywo) |Show sensor readings from any module's notifications as three-quarter rings with colored bands, a marker and a status word – one ring or a group in one row. |
|[MMM-Roomba](https://github.com/relm923/MMM-Roomba) |relm923 |Display status of local Roomba. |
|[MMM-ROVA-trashcalendar](https://github.com/jeroenpeters1986/MMM-ROVA-trashcalendar) |[jeroenpeters1986](https://github.com/jeroenpeters1986) |Display when and which type of trash will be collected by Dutch garbage service ROVA. |
|[MMM-RubbishCollection](https://github.com/nikobix/MMM-RubbishCollection) |[nikobix](https://github.com/nikobix) |Skim council website and extract rubish collection times. |
|[MMM-Scrapey](https://github.com/AndyHazz/MMM-Scrapey) |AndyHazz |Scrape a table from any webpage, choose which columns and rows you want and how often to refresh. |
|[MMM-ScreenLogic](https://github.com/parnic/MMM-ScreenLogic) |Parnic |Read data from a Pentair ScreenLogic pool system. |
|[MMM-Screen-Powersave-Notification](https://github.com/Tom-Hirschberger/MMM-Screen-Powersave-Notification) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Screensaver module which shuts the screen off if USER_PRESENCE is not received within specified timeout. Can be used as PIR module in combination with [MMM-GPIO-Notifications](https://github.com/Tom-Hirschberger/MMM-GPIO-Notifications). |
|[MMM-SenseHat](https://github.com/GEmanuel2558/MMM-SenseHat) |GEmanuel2558 |Integrates the official Raspberry Pi Sense HAT: shows temperature, humidity, pressure, optional orientation, and can control the 8×8 LED matrix (status colors or scrolling text). |
|[MMM-Sensibo](https://github.com/wlans/MMM-Sensibo) |wlans |Display real-time data from Sensibo thermostats. Features grid or list views, customizable room icons, dual temperature mode, and flexible configuration. Integrates with the Sensibo API for up-to-date thermostat information. |
|[MMM-SE-Reputation](https://github.com/ChielChiel/MMM-SE-Reputation) |[ChielChiel](https://github.com/ChielChiel) |Display your reputation of a StackExchange site (such as StackOverflow). |
|[MMM-Selfie](https://github.com/Txukie/MMM-Selfie) |Txukie |Takes a Selfie with an official Raspberry Pi Cam and can publish it to Facebook or Twitter. Needs API keys. Integrates nicely with MMM-Assistant (for voice control) and MMM-TelegramBot (for Telegram control). |
|[MMM-Selfieshot](https://github.com/BrianHepler/MMM-Selfieshot) |[Brian Hepler](https://github.com/BrianHepler) |Taking a Selfie with USB cam. |
|[MMM-Seneye](https://github.com/Si-Hill/MMM-Seneye) |Si-Hill |Connects to the Seneye Aquarium Monitor API and displays water parameters from the most recent test data. |
|[MMM-SensorGateway](https://github.com/mattileh/MMM-SensorGateway) |Mattileh |This module enables having live sensor data without touching the Pi hardware by utilizing the BLE advertisment beacons from sensors and routing that live info into MagicMirror² platform. |
|[MMM-ServerStatus](https://github.com/XBCreepinJesus/MMM-ServerStatus) |[CreepinJesus](https://github.com/XBCreepinJesus) |Check the up/down status of servers/devices on your network. |
|[MMM-Serial-Notifications](https://github.com/Tom-Hirschberger/MMM-Serial-Notifications) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Send notifications based on messages received via one/multiple serial devices. |
|[MMM-ServiceViewer](https://github.com/cybex-dev/MMM-ServiceViewer) |[cybex-dev](https://github.com/cybex-dev) |Displays all Bonjour/Avahi services on your local network in a readable format, also allowing some interaction with the services, works well with [XMMM-Xdg-Open](https://github.com/cybex-dev/MMM-XDG-OPEN). |
|[MMM-ShairportMetadata](https://github.com/surekap/MMM-ShairportMetadata) |surekap |Integrate Apple AirTunes/Airplay metadata coming via shairport-sync into the MagicMirror². Does not work with video or mirroring. |
|[MMM-Shell-Output](https://gitlab.com/khassel/MMM-Shell-Output) |[karsten13](https://gitlab.com/karsten13) |Shows output of commands executed on the host. |
|[MMM-ShellyEMMeter](https://github.com/mgarrix/MMM-ShellyEMMeter) |[mgarrix](https://github.com/mgarrix) |Display data from Shelly EM sensor. |
|[Shelly-HT](https://github.com/Medve01/Shelly-HT) |[Medve](https://github.com/Medve01) |Display data from 1 Shelly HT sensor. |
|[MMM-ShellyPlus-HT](https://github.com/IoT-Coder/MMM-ShellyPlus-HT) |[IoT-Coder](https://github.com/IoT-Coder) |Display data from Shelly+ HT sensor. Forked from Shelly-HT for Gen2 device Shelly Plus HT. |
|[MMM-Shelly-PM](https://github.com/stefanjacobs/MMM-Shelly-PM) |[stefanjacobs](https://github.com/stefanjacobs) |Display data from 1 Shelly PM sensor, forked and modified by [Shelly-HT](https://github.com/Medve01/Shelly-HT). |
|[MMM-ShellyPV](https://github.com/ChrisF1976/MMM-ShellyPV) |[ChrisF1976](https://github.com/ChrisF1976) |Monitor and display the status and energy consumption of Shelly devices, specifically focusing on devices related to solar power (PV systems) and energy usage. |
|[MMM-ShellyStatusTable](https://github.com/ChrisF1976/MMM-ShellyStatusTable) |[ChrisF1976](https://github.com/ChrisF1976) |Displays switch status and power consumption of Shelly devices via the Shelly Cloud API. Should be independent from the used devices. |
|[MMM-ShipmentTracking](https://github.com/fewieden/MMM-ShipmentTracking) |fewieden |Display your shipment tracking status. |
|[MMM-SimpleLogo](https://github.com/frdteknikelektro/MMM-SimpleLogo) |frdteknikelektro |Simply displays logo with local image file path or url. |
|[MMM-SimpleNotifyTrashDay](https://github.com/sabo10o29/MMM-SimpleNotifyTrashDay) |[sabo10o29](https://github.com/sabo10o29) |Shows trash days with simple setup. |
|[MMM-SimplePIR](https://github.com/ryanjblajda/MMM-SimplePIR) |ryanjblajda |A very simple PIR motion sensor module |
|[MMM-Skolmaten](https://github.com/retroflex/MMM-Skolmaten) |retroflex |Show school lunch menus in Sweden from skolmaten.se. |
|[MMM-Slack2](https://github.com/Jupter1/MMM-Slack2) |Jupter1 |Cycles through the newest messages of a Slack channel. |
|[MMM-SlackAnnouncements](https://github.com/Monkeyanator/MMM-SlackAnnouncements) |Hacker Home MTV |Post announcements to your mirror from a designated Slack channel. |
|[MMM-SleepWake](https://github.com/sdetweil/MMM-SleepWake) |sdetweil |Use an external source for motion detection, like a web camera. |
|[MMM-SmartWebDisplay](https://github.com/ItsMeBrille/MMM-SmartWebDisplay) |ItsMeBrille |An iFrame module to display web content (including YouTube, IP cameras, etc.). Several rotating URL, autorefresh and remote control of the URL to display, Next/Prev/Play/Stop. [MMM-SmartWebDisplay forum](https://forum.magicmirror.builders/topic/9750/mmm-smartwebdisplay-display-web-contents-including-youtube-on-your-mm). |
|[MMM-SnmpIntSpeed](https://github.com/irsheep/MMM-SnmpIntSpeed) |irsheep |Uses SNMP to display bandwidth usage from a network device interface. |
|[MMM-Solar](https://github.com/tkrywit/MMM-Solar) |tkrywit |Display statistics from your Enphase Energy microinverter PV system. |
|[MMM-SolarEdge](https://github.com/st3v0rr/MMM-SolarEdge) |[st3v0rr](https://github.com/st3v0rr) |Display live data and statistics from your SolarEdge inverter system. PV and optional battery support. |
|[MMM-SolarEdge](https://github.com/bertieuk/MMM-SolarEdge) |bertieuk |Display statistics from your SolarEdge PV inverter system. |
|[MMM-SolarEdgeLite](https://github.com/jeroenpeters1986/MMM-SolarEdgeLite) |[jeroenpeters1986](https://github.com/jeroenpeters1986) |Display simple statistics from your SolarEdge (based on bertieuk). |
|[MMM-Solarman](https://github.com/utzl/MMM-Solarman) |utzl |Display statistics from the Solarman API, e.g. from Bosswerk PV inverter. |
|[MMM-Soliscloud](https://github.com/dekinet/MMM-Soliscloud) |dekinet |Display Soliscloud inverter data. |
|[MMM-SolaxPV](https://github.com/KayosPi/MMM-SolaxPV) |KayosPi |Monitor a Solax inverter using the API. Text and graphical layouts available. |
|[MMM-Solunar](https://github.com/poolis/MMM-Solunar) |poolis |Display day rating and optimal fishing/hunting times based on the Solunar theory. |
|[MMM-Sonarr](https://github.com/gravitykillseverything/MMM-Sonarr) |gravitykillseverything |Displays recent downloads and upcoming monitored TV Shows from Sonarr. |
|[MMM-Sonos](https://github.com/tbouron/MMM-Sonos) |[tbouron](https://github.com/tbouron) |Display playing tracks on your Sonos network. |
|[MMM-Sonos](https://github.com/matskkolstad/MMM-Sonos) |[matskkolstad](https://github.com/matskkolstad) |Automatically discovers your Sonos groups and shows rich now-playing cards with album art, grouping, and layout controls. |
|[MMM-Spotify-Sonos](https://github.com/AndreasHagman/MMM-Spotify-Sonos) |AndreasHagman |Search Spotify for tracks and playlists, play them now or add them to the queue, and choose which Sonos speaker or speaker group they play on — controlled directly over your local network. |
|[MMM-SpaceLaunch](https://github.com/TouaregWarrior/MMM-SpaceLaunch) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays the next scheduled spacecraft launch - Global launches. |
|[MMM-StarfieldSaver](https://github.com/calicopizzadelivery/MMM-StarfieldSaver) |calicopizzadelivery |Idle-triggered screensaver with a Windows-3D-Starfield-style animation and a drifting digital clock, to reduce burn-in on always-on displays. Dismisses on any touch/mouse/keyboard activity. |
|[MMM-StatusPageIo](https://github.com/spydersoft-consulting/MMM-StatusPageIo) |[Spydersoft Consulting](https://github.com/spydersoft-consulting) |Display incidents and component status from a StatusPage.io site. |
|[MMM-StopwatchTimer](https://github.com/Klettner/MMM-StopwatchTimer) |[Klettner](https://github.com/Klettner) |Display an alert-style timer or stopwatch. Controllable via notifications or the [MM-Remote](https://github.com/Klettner/MM-Remote) android app. |
|[MMM-Strava](https://github.com/ianperrin/MMM-Strava) |ianperrin |Display your activity data from [Strava.com](https://www.strava.com). |
|[MMM-StravaWeekInBike](https://github.com/tylerstambaugh/MMM-StravaWeekInBike) |[tylerstambaugh](https://github.com/tylerstambaugh) |Simple display of basic ride stats from [Strava](https://www.strava.com) for a rolling window of time. |
|[MMM-Strava-Last-Activity-Map](https://github.com/tylerstambaugh/MMM-Strava-Last-Activity-Map) |[tylerstambaugh](https://github.com/tylerstambaugh) |Shows the map of your last public activity uploaded to [Strava](https://www.strava.com) along with the title, date, distance and time. |
|[MMM-StreamerStatus](https://github.com/brandaorafael/MMM-StreamerStatus) |[brandaorafael](https://github.com/brandaorafael) |Show which streamers from your list are currently live on Twitch, Kick, and YouTube. Displays name, platform, current game/category, and live viewer count. List and card display styles. |
|[MMM-SunnyPortal](https://github.com/linuxtuxie/MMM-SunnyPortal) |linuxtuxie |Display the current, monthly and yearly power output of your SunnyPortal Solar Panels.(<https://www.sunnyportal.com>). |
|[MMM-Sunsynk](https://github.com/TouaregWarrior/MMM-Sunsynk/) |[TouaregWarrior](https://github.com/TouaregWarrior) |Shows your Sunsynk solar and battery installation in real time. Includes animated energy flows, battery status, grid import/export, household consumption, daily statistics, and estimated solar self-sufficiency. |
|[MMM-SweepClock](https://github.com/mumblebaj/MMM-SweepClock) |[mumblebaj](https://github.com/mumblebaj) |Display a classic railway clock. |
|[MMM-Swipe](https://github.com/Simon089/MMM-Swipe) |Simon089 |Uses 2 HC-SR04 ultrasonic sensors to determing hand position to produce a "Swipe Left", "Swipe Right", or "Press". |
|[MMM-Synology-Download_Station](https://github.com/TAGinside/MMM-Synology-Download_Station) |TAGinside |Display Synology Download Station tasks. Auto-hide when no tasks. |
|[MMM-synology-ds](https://github.com/Thlb/MMM-synology-ds) |Thlb |Display Synology Download Station tasks. |
|[MMM-SynologySurveillance](https://github.com/Tom-Hirschberger/MMM-SynologySurveillance) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Display the video streams of cameras connected to your Synology Disc Stations and control their positions. |
|[MMM-syslog](https://github.com/marcinomen/MMM-syslog) |marcinomen |API for sending notifications to your mirror. |
|[MMM-SystemInfo](https://github.com/dientuki/MMM-SystemInfo) |dientuki |Get a lot of system stats from a PC board like CPU usage, ram usage, disk usage, CPU temperature, volume, internet status and private IP and status, beside that you can configure your WiFi network to create a QR code. |
|[MMM-SystemMonitor](https://github.com/btastic/MMM-SystemMonitor) |[btastic](https://github.com/btastic) |Shows system stats similar to MMM-SystemStats. |
|[MMM-SystemStats](https://github.com/fry0815/MMM-SystemStats) |fry0815 |Shows Raspberry Pi system stats like CPU temperature, free Ram, System load, and Uptime. This is an active fork, the original module was abandoned. |
|[MMM-SystemTemperature](https://github.com/MagicMirrorModules/MMM-SystemTemperature) |KristjanESPERANTO |Display your processor temperature. Optional: Shut down your system safely if the temperature is too high (using MMM-Remote-Control). |
|[MMM-Tado](https://github.com/WouterEekhout/MMM-Tado) |[WouterEekhout](https://github.com/WouterEekhout) |Display information from your Tado Smart Thermostat. |
|[MMM-TelegramBot](https://github.com/MMRIZE/MMM-TelegramBot) |MMRIZE |Interact with your mirror via Telegram. |
|[MMM-TelegramCommands](https://github.com/doctorfree/MMM-TelegramCommands) |[doctorfree](https://github.com/doctorfree) |Creates and manages Telegram commands to control a MagicMirror² via the MirrorCommandLine tools. MMM-TelegramCommands requires the installation and configuration of the [MMM-TelegramBot](https://github.com/MMRIZE/MMM-TelegramBot) module and the [MirrorCommandLine](https://gitlab.com/doctorfree/MirrorCommandLine) suite of command line utilites for the MagicMirror². |
|[MMM-Temp2IOT](https://github.com/ChrisF1976/MMM-Temp2IOT) |ChrisF1976 |Display temperature readings from [Temp2IOT](https://github.com/100prznt/Temp2IoT) sensors. |
|[MMM-temp-ds18b20](https://github.com/Thlb/MMM-temp-ds18b20) |Thlb |Display DS18B20 sensor's temperature. |
|[MMM-TFL-Arrivals](https://github.com/ryck/MMM-TFL-Arrivals) |MMM-TFL-Arrivals |This module gets real time arrival predictions for specifc stops using the TfL API. |
|[MMM-Thingiverse](https://github.com/appdevelopmentandsuch/MMM-Thingiverse) |appdevelopmentandsuch |View the latest popular things on Thingiverse. |
|[MMM-Tibber](https://github.com/ottopaulsen/MMM-Tibber) |ottopaulsen |Show electricity related data for Tibber customers. Shows power, prices, consumption, voltage, current and more. |
|[MMM-TitanSchoolMealMenu](https://github.com/evanhsu/MMM-TitanSchoolMealMenu) |evanhsu |Retrieves school meal menus from the LinqConnect (formerly Titan Schools) API (api.linqconnect.com). |
|[MMM-toggle-by-mqtt](https://github.com/moejetz/mmm-toggle-by-mqtt) |moejetz |Shows/hides modules and turns on/off hdmi display based on mqtt command. |
|[MMM-TokenUsage](https://github.com/ago1776/MMM-TokenUsage) |ago1776 |Daily AI token usage as stacked gradient bars (e.g. Claude + OpenAI) rendered from a data.json you feed it. No API key. |
|[MMM-Toon](https://github.com/MichMich/MMM-Toon) |MichMich |Disply information from the Toon Thermostat. |
|[MMM-Touch](https://github.com/gfischershaw/MMM-Touch) |gfischershaw |Universal touch gesture commander using touchscreen. |
|[MMM-TouchButton](https://github.com/Tom-Hirschberger/MMM-TouchButton) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Add clickable buttons to send notifications or run commands. |
|[MMM-TPLink](https://github.com/slametps/MMM-TPLink) |[Slamet PS](https://github.com/slametps) |Display the status of TPLink lights/plugs in your local network. |
|[MMM-TranslatedMessages](https://github.com/ahmedwab/MMM-TranslatedMessages) |[ahmedwab](https://github.com/ahmedwab) |The MMM-Display a given list of messages translated to language inputted. |
|[MMM-TRV-WastePlan](https://github.com/reidarw/MMM-TRV-WastePlan) |[reidarw](https://github.com/reidarw) |Display the waste plan for your destination in Trondheim, Norway. |
|[MMM-TuyaSL](https://github.com/slametps/MMM-TuyaSL) |[Slamet PS](https://github.com/slametps) |Display the status of smarthome devices based on Tuya IoT-Platform (managed by SmartLife app). |
|[MMM-Transmission](https://github.com/nikxif/MMM-Transmission) |[nikxif](https://github.com/nikxif) |Connect to the Transmission BitTorrent client and display current torrent list information. |
|[MMM-UKPowerGrid](https://github.com/TouaregWarrior/MMM-UKPowerGrid/) |[TouaregWarrior](https://github.com/TouaregWarrior) |A compact overview of Great Britain's electricity network. No API key required. |
|[MMM-UniFi-Voucher](https://github.com/bacherd/MMM-UniFi-Voucher) |bacherd |Displays UniFi hotspot vouchers. |
|[MMM-UniFiHotspotVouchers](https://github.com/rroach3753/MMM-UniFiHotspotVouchers) |[Rickey Roach](https://github.com/rroach3753) |Display UniFi Hotspot Vouchers for UniFi Hotspot Portal Access. |
|[MMM-UPSBattery](https://github.com/miniboathead/MMM-UPSBattery) |[Souperman](https://github.com/miniboathead) |Display the stats for your Waveshare UPS HAT (E) Battery with various metrics. |
|[MMM-GoveeSmartHomeStatus](https://github.com/rroach3753/MMM-GoveeSmartHomeStatus) |[Rickey Roach](https://github.com/rroach3753) |Displays your Govee Smart Devices. |
|[MMM-UniFiGuestWiFi](https://github.com/rroach3753/MMM-UniFiGuestWiFi) |[Rickey Roach](https://github.com/rroach3753) |Displays a QR code to scan to connect along with voucher code or portal password to a UniFi Guest WiFi network making use of the Hotspot Portal Feature. |
|[MMM-AnkerDeviceStatus](https://github.com/rroach3753/MMM-AnkerDeviceStatus) |[Rickey Roach](https://github.com/rroach3753) |Displays Anker SOLIX and supported Wi-Fi power device status. |
|[MMM-Universal-Pir](https://gitlab.com/khassel/MMM-Universal-Pir) |[karsten13](https://gitlab.com/karsten13) |A simple PIR motion sensor module where you can specify your own commands for controlling gpio and screen. |
|[MMM-UniFiProtect](https://github.com/awestley/MMM-UniFiProtect) |awestley |UniFi Protect: live camera video (fMP4/MSE), motion and doorbell alerts, smart (AI) detection events. Auth, WebSockets, and streaming run in node_helper.js on the mirror; the browser gets video segments, snapshots, and notifications. |
|[unRAID-MMM](https://github.com/artificialai223/unRAID-MMM) |artificialai223 |Displays live system statistics from your unRAID server using its GraphQL API. |
|[MMM-updateFromStdOut](https://github.com/msteinkogler/MMM-updateFromStdOut) |msteinkogler |Display temperature readings from a USB DVB-T stick acting as a 433Mhz SDR, receiving input from a cheap wireless weather sensor (GT-WT-01). |
|[MMM-uptimerobot](https://github.com/mrVragec/MMM-uptimerobot) |mrVragec |Display monitor data (online/offline detection) from <https://uptimerobot.com/>. |
|[MMM-UptimeRobot-Modern](https://github.com/kaczmar986/MMM-UptimeRobot-Modern) |kaczmar986 |Display monitor data (online/offline detection) from <https://uptimerobot.com/>. Fork of [MMM-uptimerobot](https://github.com/mrVragec/MMM-uptimerobot) using `fetch` instead of `request`|
|[MMM-uptimekuma](https://github.com/MikeBishop/MMM-uptimekuma) |MikeBishop |Display monitor data (online/offline detection) from selfhosted <https://github.com/louislam/uptime-kuma>. |
|[MMM-UserPresenceToMQTT](https://github.com/olexs/MMM-UserPresenceToMQTT) |olexs |Publish USER_PRESENCE from PIR or motion detector modules to MQTT, allowing to use the mirror as a smart home presence sensor. |
|[MMM-ValheimServer](https://github.com/Gregoid88/MMM-ValheimServer) |Gregoid88 |Display live Valheim dedicated server status via A2S query — online/offline, player count, and world name. No external APIs, no npm install required. |
|[MMM-ValuesByNotification](https://github.com/Tom-Hirschberger/MMM-ValuesByNotification) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Display the values of messages of notifications. Titles, icons, reformatting and parsing are supported. |
|[MMM-VartaESS](https://github.com/deg0nz/MMM-VartaESS) |deg0nz |Displays data from Varta Energy Storage Systems and can be used as data source for [MMM-EnergyMonitor](https://github.com/deg0nz/MMM-EnergyMonitor). |
|[MMM-VietNamEventsCalendar](https://github.com/phungorquan/MMM-VietNamEventsCalendar) |[phungorquan](https://github.com/phungorquan) |Display your google calendar, VietNam or your country events and your personal events. |
|[MMM-VinylCollection](https://github.com/dentrass/MMM-VinylCollection) |dentrass |Displays your Discogs vinyl collection with stats and random albums. |
|[MMM-WasteCollectionWuerzburg](https://github.com/mercredo/MMM-WasteCollectionWuerzburg) |[mercredo](https://github.com/mercredo) |Keep track of Würzburg (and surrounding areas) waste collection dates so you know when to put your garbage out. |
|[MMM-WatchDog](https://github.com/MichMich/MMM-WatchDog) |MichMich |Keeps an eye on your UI and quits app in case the UI crashes. If you combine this with the PM2 process manager, MM2 will automaticly restart after a UI failure. |
|[MMM-Wattvision](https://github.com/vincep5/MMM-Wattvision) |vincep5 |Displays energy consumption from Wattvision. |
|[MMM-WestBerksBinDay](https://github.com/hdurdle/MMM-WestBerksBinDay) |hdurdle |Displays next refuse and recycling collections for West Berkshire (UK) houses based on Unique Property Reference Number. |
|[MMM-WebView](https://github.com/Iketaki/MMM-WebView) |[Iketaki](https://github.com/Iketaki) |Embed any web pages by using a webview instead of an iframe. |
|[MMM-Whoshome](https://github.com/yedidiaklein/MMM-whoshome) |YedidiaKlein |Get info about who is home, based on ping to cell phone. Like Mrs. Weasley clock. |
|[MMM-Widget](https://github.com/ulrichwisser/MMM-Widget) |ulrichwisser |Inserting, evaluating, excuting external web widgets on MM. |
|[MMM-WifiLink](https://github.com/ago1776/MMM-WifiLink) |ago1776 |iOS-style Wi-Fi signal bars coloured by link quality, read from iw (real dBm). Linux only, no API key. |
|[MMM-WiFiPassword](https://github.com/TeraTech/MMM-WiFiPassword) |TeraTech |Displays WiFi password and QR code. |
|[MMM-WootDeals](https://github.com/AdamKogut/MMM-WootDeals) |AdamKogut |Displays Woot! featured daily deals in a carousel like grid. |
|[MMM-WS281X-Server](https://github.com/coderpussy/MMM-WS281X-Server) |c0d3rpu55y |Have ws2812 LEDs on your mirror with [RPI-WS2812-Server](https://github.com/tom-2015/rpi-ws2812-server). |
|[MMM-Xdg-Open](https://github.com/cybex-dev/MMM-XDG-OPEN) |[cybex-dev](https://github.com/cybex-dev) |Opens a file, URL, etc using default applications for a particular MIME, all done by using the [Notification Mechanism](https://github.com/MagicMirrorOrg/MagicMirror/wiki/notifications). |
|[MMM-xiaomi](https://github.com/mirko3000/MMM-xiaomi) |mirko3000 |Integrate temperature and humidity from your xiaomi smarthome system. |
|[MMM-Yeelight](https://github.com/slametps/MMM-Yeelight) |[Slamet PS](https://github.com/slametps) |Display the status of Yeelight bulbs in your local network. |
|[MMM-YouLess2](https://github.com/eckonator/MMM-YouLess2) |[Eckonator](https://github.com/eckonator) |This module reads from a YouLess energy meter in your network to display a gauge of realtime energy usage information. It´s a optimized fork from QNimbus first module. |
|[MMM-YouLess](https://github.com/QNimbus/MMM-YouLess) |QNimbus |This module reads from a YouLess energy meter in your network to display realtime energy usage information. |
|[MMM-YouTubeWebView](https://gitlab.com/doctorfree/MMM-YouTubeWebView) |[doctorfree](https://github.com/doctorfree) |Embed YouTube videos and playlists using the Electron webview tag rather than an iframe. May assist access to YouTube videos blocked in an iframe. |
|[mmm-zabbix-alerts](https://github.com/spectroman/mmm-zabbix-alerts) |Spectroman |Show the status of triggers from Zabbix via API calls. |

### Voice Control

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-Assistant](https://github.com/rahil234/MMM-Assistant) |rahil234 |Modular, offline-first voice assistant for MagicMirror² processes the user input using AI running locally or cloud. |
|[MMM-GoogleTTS](https://github.com/MMRIZE/MMM-GoogleTTS) |MMRIZE |Text-to-Speech module with Google Cloud TTS API. Give a voice to your Mirror. |
|[MMM-Hive](https://github.com/NateBrownProjects/MMM-Hive) |NateBrownProjects |Implements H.I.V.E AI into your mirror. |
|[MMM-Hotword2](https://github.com/MMRIZE/MMM-Hotword2) |MMRIZE |Hotword detector / Voice Commander / Utterance recorder with Picovoice. |
|[MMM-kalliope](https://github.com/kalliope-project/MMM-kalliope) |sispheor |Control MM from Kalliope assistant. |
|[MMM-MirrorMirrorOnTheWall](https://github.com/joanaz/MMM-MirrorMirrorOnTheWall) |joanaz |Alexa voice control to show/hide modules, search for images or Youtube video, and display them with the search term on the mirror. |
|[MMM-OTIS](https://github.com/RaxoCoding/MMM-OTIS) |RaxoCoding |Machine learning AI to take input and pass it through the AI to get an answer, best use is when combined with other modules to have full control over MagicMirror² with voice. |
|[MMM-Polly](https://github.com/dgburr/MMM-Polly) |dgburr |Text-to-Speech using Amazon Polly. |
|[MMM-TTS](https://github.com/fewieden/MMM-TTS) |fewieden |Offline Text-To-Speech based on festival. |
|[MMM-Voice-Commands](https://github.com/Veldrovive/MMM-Voice-Commands) |Veldrovive |Highly configurable voice control based on annyang. |
|[MMM-Voice-Control](https://github.com/dr4ke616/MMM-Voice-Control) |dr4ke616 |Voice control based on annyang. |
|[MMM-WhisperGPT](https://github.com/Nikro/MMM-WhisperGPT) |Nikro |Adds a personal ChatGPT (3.5) voice-controlled (through PicoVoice, Whisper, Mimic3) assistant. |
|[MMM-Voice-Offline](https://github.com/Michdo93/MMM-Voice-Offline) |[Michdo93](https://github.com/Michdo93) |Offline voice control with wake word ("Hallo Spiegel", "Magic Mirror") using Whisper and Silero VAD via sherpa-onnx – no cloud, no Python, German and English; profiles, pages, own commands, MMM-voice compatible protocol. Modernized successor of MMM-voice. |
|[MMM-WebSpeechTTS](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS) |KristjanESPERANTO |A text-to-speech module that uses the browser's Web Speech API.<br><br>Let a voice greet you when your MagicMirror starts up — have the time read aloud at the touch of a button — etc.<br>Other modules can send notifications to this module so that they will be read aloud. |

### Weather

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMM-2Day-NOAA-Forecast](https://github.com/jinserk/MMM-2Day-NOAA-Forecast) |jinserk |Show 4 consecutive 12-hr forecast, provided by [NOAA National Weather Service API](https://www.weather.gov/documentation/services-web-api). No user registration nor API-key required. |
|[MMM-3Day-Forecast](https://github.com/nigel-daniels/MMM-3Day-Forecast) |[nigel-daniels](https://github.com/nigel-daniels) |Simple display of today, tomorrow & next-day, designed to work with MMM-Weather-Now. Now uses WeatherAPI as Open Weather reduced the free service :( If you installed an older version ( < 6 May 2024 ), please update and get a new api key! |
|[MMM-AareGuru](https://github.com/buge/MMM-AareGuru) |[buge](https://github.com/buge) |Displays the temperature from [aare.guru](https://aare.guru) for the river Aare in Switzerland (in Brienz, Interlaken, Thun, Bern, Hagneck, Biel or Brugg). |
|[MMM-AccuWeatherForecastDeluxe](https://github.com/maxbethge/MMM-AccuWeatherForecastDeluxe) |maxbethge |Display weather information using the AccuWeather API. |
|[MMM-Airly](https://github.com/mstarzec386/MMM-Airly) |mstarzec386 |Air pollution in Polish cities. Data from [airly](https://airly.eu). |
|[MMM-AirNow](https://github.com/nigel-daniels/MMM-AirNow) |[nigel-daniels](https://github.com/nigel-daniels) |Simple display of air quality based on the US AirNow API. |
|[MMM-airquality](https://github.com/PierreGode/MMM-airquality) |Pierre Gode |Display air quality and Pollen information using data from the ambee API.<br>**Note:** API key is only available with a business email address. |
|[MMM-AIWallpaper](https://github.com/AJOCHAM/MMM-AIWallpaper) |ajocham |Weather aware background image generator using a free AI service, which is highly configureable |
|[MMM-AlplakesLiveTemperature](https://github.com/teemoo7/MMM-AlplakesLiveTemperature) |[teemoo7](https://github.com/teemoo7) |Display live temperature of a given lake in the Alps (Switzerland, Italy, France, ...). Based on [Alplakes](https://www.alplakes.eawag.ch/) API. |
|[MMM-AmbientWeather](https://github.com/hearter20176/MMM-AmbientWeather) |[hearter20176](https://github.com/hearter20176) |A modern, real-time Ambient Weather display featuring liquid-glass UI, 3D animated weather icons, dynamic AQI and UV gradients, and realtime data streaming via the Ambient Weather Realtime API. |
|[MMM-AnimatedWeatherBackgrounds](https://github.com/hearter20176/MMM-AnimatedWeatherBackgrounds) |[hearter20176](https://github.com/hearter20176) |Full-screen looping video backdrops that change with the current weather condition and time of day. Meant to sit behind the other modules on a MagicMirror page. |
|[MMM-AQI](https://github.com/ryck/MMM-AQI) |ryck |Get the Air Quality Index (AQI) using the World Air Quality Index project API. |
|[MMM-aqicn](https://github.com/gpailler/MMM-aqicn) |[gpailler](https://github.com/gpailler) |Display the air quality index from [aqicn](https://aqicn.org) project. |
|[MMM-AuroraForecast](https://github.com/damithsj/MMM-AuroraForecast) |[damithsj](https://github.com/damithsj) |Displays aurora viewing probability for your location along with the 3-day Kp index forecast from NOAA. |
|[MMM-AuroraWatchUK](https://github.com/AndyHazz/MMM-AuroraWatchUK) |AndyHazz |Display Aurora alerts when visibility is likely in the UK. |
|[MMM-aviationwx](https://github.com/stuloh/MMM-aviationwx) |stuloh |Display aviation weather (METAR) and FAA delay data for continental U.S. airports. |
|[MMM-bergfex](https://gitlab.com/MajorChris1983/MMM-bergfex) |MajorChris1983 |Displays snow reports from bergfex.at. Countries provided by bergfex.at can be configured and set. |
|[MMM-Buienradar](https://github.com/StefanNienhuis/MMM-Buienradar) |StefanNienhuis |Shows a map with the weather forecast provided by Buienradar. |
|[MMM-CanadianPublicWeatherAlerts](https://github.com/aSouchereau/MMM-CanadianPublicWeatherAlerts) |aSouchereau |Gets weather watches, warnings, and advisories for user specified regions. Using alert data published by Environment Canada. |
|[MMM-ChameleonWeather](https://github.com/ChrisF1976/MMM-ChameleonWeather) |[ChrisF1976](https://github.com/ChrisF1976) |A fun and visually dynamic module that shows a chameleon whose appearance changes depending on the temperature and weather conditions. |
|[MMM-DefaultWeatherAnimated](https://github.com/MatthiPi/MMM-DefaultWeatherAnimated) |MatthiPi |Adds animated icons and changes layout of default weather plugin. |
|[MMM-DHT-Sensor](https://github.com/grenagit/MMM-DHT-Sensor) |Grena |Display the current temperature and humidity from DHT11, DHT22 and AM2302 sensors. |
|[MMM-DHT22](https://github.com/J0n4e/MMM-DHT22) |J0n4e |Displays temperature/humidity readings from DHT22 sensor. |
|[MMM-dht22](https://github.com/Jopyth/MMM-dht22) |Jopyth |Displays temperature/humidity readings from DHT22 sensor connected via GPIOs. |
|[MMM-DHT](https://github.com/ckoutavas/MMM-DHT) |ckoutavas |Reads the temperature and humidity from a DHT22 sensor and displays one or both with custom coloring based on a temperature/humidity range you specify. |
|[MMM-DWD-Pollen](https://github.com/carstendirks/MMM-DWD-Pollen) |carstendirks |Displays Pollen data from DWD for Germany. |
|[MMM-DWD-WarnWeather](https://github.com/LukeSkywalker92/MMM-DWD-WarnWeather) |LukeSkywalker92 |Displays weather warnings for Germany. |
|[MMM-DWDWarnings](https://github.com/mazim-co/MMM-DWDWarnings) |mazim |Shows official weather warnings from the German weather service (Deutscher Wetterdienst, DWD) for your region. |
|[MMM-DynamicWeather](https://github.com/scottcl88/MMM-DynamicWeather) |scottcl88 |A heavily configurable module to display different animations based on current weather and show customized event effects. |
|[MMM-EnvCanada](https://github.com/CharlesMorris78/MMM-EnvCanada) |CharlesMorris78 |Display weather forecast information from Environment Canada. |
|[MMM-evcc-SolarYield](https://github.com/Coernel82/MMM-evcc-SolarYield) |Coernel82 |Display the solar yield prognosis using the [evcc](https://evcc.io/)-API. |
|[MMM-Farevarsel](https://github.com/mabahj/MMM-Farevarsel) |mabahj |Shows the text based weather alerts from the Norwegian Meteorological Institute (the Yr weather providers). Norwegian language only. |
|[MMM-FF-multigeiger](https://github.com/shin10/MMM-FF-multigeiger) |shin10 |Show radiation charts from [https://multigeiger.citysensor.de](https://multigeiger.citysensor.de). |
|[MMM-FHEM](https://github.com/BenRoe/MMM-FHEM) |BenRoe |Display Readings/Values from your FHEM device like temperature or humidity. |
|[MMM-Flo](https://github.com/kagjerde/MMM-Flo) |KAG |Displays tide table for Norway. |
|[MMM-FloGraph](https://github.com/kagjerde/MMM-FloGraph) |KAG |Displays tide graph for Norway. |
|[MMM-FOSHKplugin-PWS-Observations](https://github.com/git-olicat/MMM-FOSHKplugin-PWS-Observations) |[olicat](https://github.com/git-olicat) |Display local current weather data from your PWS via [FOSHKplugin](https://foshkplugin.phantasoft.de/generic) (Ecowitt, Wunderground). |
|[MMM-GPollen](https://github.com/martijndoes/MMM-GPollen) |[martijndoes](https://github.com/martijndoes) |Displays the pollen information (in table or map form) for your location based on the Google API. |
|[MMM-HDC1080](https://github.com/MichiMich/MMM-HDC1080) |MichiMich |Display the temperature and humidity of the I2C-based HDC1080-sensor. |
|[MMM-HeatMaps](https://github.com/nonguyen1/MMM-HeatMaps) |nonguyen1 |Visualize data as heatmaps, charts, and more. A lightweight wrapper over Heat.js with live file updates. |
|[MMM-IndoorClimate-Endpoint](https://github.com/buxxi/MMM-IndoorClimate-Endpoint) |buxxi |This module exposes a HTTP-endpoint on the MagicMirror² that can receive the indoor temperature and/or humidity and then emits that value as notification "INDOOR_TEMPERATURE"/"INDOOR_HUMIDITY". |
|[MMM-IndoorTemp](https://github.com/sebastianhodapp/MMM-IndoorTemp) |sebastianhodapp |The module emits the notification "INDOOR_TEMPERATURE" to display the indoor temperature received via a subscribed MQTT topic in the default [Current Weather module](https://github.com/MagicMirrorOrg/MagicMirror/tree/develop/modules/default/currentweather). |
|[MMM-IQAir](https://github.com/PavlenkoM/MagicMirror-IQAir) |[PavlenkoM](https://github.com/PavlenkoM) |Air quality widget based on [IQAir API](https://www.iqair.com). |
|[MMM-LaMeteoAgricole](https://github.com/Kamasoutra/MMM-LaMeteoAgricole) |[Kamasoutra](https://github.com/Kamasoutra) |Display French agricultural weather from lameteoagricole.net. No API key required — data is scraped directly. Shows current conditions, hourly and 10-day forecast, rain by the minute. |
|[MMM-LiveX](https://github.com/rdmiller/MMM-LiveX) |[rdmiller](https://github.com/rdmiller) |The live globe from [livex.earth](https://livex.earth/), lit by the real Sun: day and night, city lights, hourly clouds, radar, the aurora, satellites, launches and hazards. No API key required. |
|[MMM-LocalTemperature](https://github.com/glitch452/MMM-LocalTemperature) |glitch452 |Show the temperature and/or humidity from a DHT11, DHT22, or AM2302 sensor. |
|[MMM-loldht22](https://github.com/cslev/MMM-loldht22) |cslev |Show the temperature and humidity from a DHT22 sensor. This module uses the loldht_22 library and can work inside a docker container, i.e., when your Magicmirror² is inside a docker. Lot of settings can be made for how the temperature/humidity data are shown. Change colors, icons, layout, as well as, define threshold values when icons/colors should change according to the temperature. |
|[MMM-Luftdaten](https://github.com/pixxelfriend/MMM-Luftdaten) |[pixxelfriend](https://github.com/pixxelfriend) |Displays data (particulate matter PM2.5/PM10, temperature, pressure) from air quality sensors, connected to [sensor.community](https://sensor.community) or local wifi. |
|[MMM-MarineWeather](https://github.com/grenagit/MMM-MarineWeather) |Grena |Display the current marine weather (water and air temperatures, wind and wave conditions). |
|[MMM-MarsWeather](https://github.com/rcollie/MMM-MarsWeather) |rcollie |Display current weather on Mars as provided by The {MAAS} API. |
|[MMM-MCHF-Air](https://github.com/FoggEyez/MMM-MCHF-Air) |[FoggEyez](https://github.com/FoggEyez) |Regional US AirNow observations and active National Weather Service alerts. Public preview. |
|[MMM-MCHF-Atmos](https://github.com/FoggEyez/MMM-MCHF-Atmos) |[FoggEyez](https://github.com/FoggEyez) |Current-weather snow, frost, rain and heat effects; native weather or Open-Meteo. Public preview. |
|[MMM-MCHF-Luna](https://github.com/FoggEyez/MMM-MCHF-Luna) |[FoggEyez](https://github.com/FoggEyez) |Offline NASA-textured Moon with continuously calculated phase lighting. Public preview. |
|[MMM-Metar](https://github.com/calonmerc/MMM-Metar) |[calonmerc](https://github.com/calonmerc) |Display METAR data for airports world-wide. (optionally no formatting) |
|[MMM-MetarTaf](https://github.com/PeanutToes6/MMM-MetarTaf) |[PeanutToes6](https://github.com/PeanutToes6) |Displays decoded METAR observations and optional TAF forecasts for any airport with an ICAO code, with wind direction arrows and runway diagrams. No API key required. AI-assisted (written with Claude). |
|[MMM-Meteo](https://github.com/FabienBounoir/MMM-Meteo) |[FabienBounoir](https://github.com/FabienBounoir) |Current weather and the next days as temperature range bars, colored by the weather. Data from [Open-Meteo](https://open-meteo.com): free, no API key. French labels, no dependencies. |
|[MMM-meteoblueCurrent](https://github.com/Bangee44/MMM-meteoblueCurrent) |Bangee44 |Display current weather based on the Meteoblue.com API. |
|[MMM-Moon](https://github.com/EnderFlop/MMM-Moon) |EnderFlop |Displays moonrise, moonset, and an image of the moon using AstronomyAPI. |
|[MMM-MoonClear](https://github.com/ago1776/MMM-MoonClear) |ago1776 |Clean comic moon phase with sunrise/sunset flanking the moon (SunCalc, no API key). |
|[MMM-MoonPhase](https://github.com/NolanKingdon/MMM-MoonPhase) |Nolan Kingdon |Presents the real-time moon phase. |
|[MMM-MyDutchWeather](https://github.com/htilburgs/MMM-MyDutchWeather) |HTilburgs |Displays local Dutch weather from the KNMI 10-minutes netwerk. |
|[MMM-MyWeather](https://github.com/martinkooij/MMM-MyWeather) |Martin Kooij |Weather module based on the Weatherbit API. |
|[MMM-MyWeatherForecast](https://github.com/htilburgs/MMM-MyWeatherForecast) |HTilburgs |Simple Weather module based on the free PiratesWeather API. |
|[MMM-nest](https://github.com/xiujunma/MMM-nest) |xiujunma |Display live data from Google Nest thermostats. It uses the homebridge-nest API client under the hood, giving you quick access to ambient temperature, humidity, operating mode, and HVAC status for every thermostat on your Nest account. |
|[MMM-NestRemoteThermostat](https://github.com/sisimomo/MMM-NestRemoteThermostat) |[sisimomo](https://github.com/sisimomo) |Display a Nest Like thermostat from a remote sensor that is capable to POST values through HTTP protocol. It is designed to be generic. Useful when having Home Assistant and MagicMirror². |
|[MMM-NL-rain-intensity](https://github.com/thekampany/MMM-NL-rain-intensity) |theKampany |Do I need an umbrella when i go out, or shall i take my chances? Shows rainintensity for a location in the Netherlands in the next hour. |
|[MMM-NOAA3](https://github.com/mumblebaj/MMM-NOAA3) |mumblebaj |Different providers for users to choose from. Shows current plus 3 day forecast. Mouseover shows forecast, with Air, UV, Humidity, Sunrise and Set. |
|[MMM-NOAAV4](https://github.com/cowboysdude/MMM-NOAAV4) |Cowboysdude |Dusted off and redone... this is V4 of one of the 1st weather modules on MagicMirror. Weather, UV, air quality, moon phase and NWS alerts. v4 of MMM-NOAA3, rebuilt for MagicMirror 2.3x / Node 22+. |
|[MMM-NOAAAlerts](https://github.com/mmtsweng/MMM-NOAAAlerts) |[mmtsweng](https://github.com/mmtsweng) |Displays current local weather warning and alerts from NOAA's [free api](https://www.weather.gov/documentation/services-web-api). |
|[MMM-NOAAForecast](https://github.com/supermem613/MMM-NOAAForecast) |supermem613 |Displays weather forecast information from NOAA for locations in the United States and its territories. Drop-in replacement for MMM-OpenWeatherForecast. (free, no API keys needed) |
|[MMM-NOAATides](https://github.com/crice009/MMM-NOAATides) |[crice009](https://github.com/crice009) |Graph daily low and high tide predictions for a given NOAA tide station, and measured data as it is reported. Data is pulled from [NOAA-tidesandcurrents](https://tidesandcurrents.noaa.gov/map/index.html). Data is a free service - no API key. |
|[MMM-OneCallWeather](https://github.com/MagicMirrorModules/MMM-OneCallWeather) |KristjanESPERANTO |Comprehensive weather module with customizable forecast layouts and separate rain/snow display. Features temperature-based snow depth calculation using scientific ratios for accurate estimates. Includes time-windowed weather alerts with automatic deduplication. Choose from multiple icon sets including animated SVGs. |
|[MMM-OpenmapWeather](https://github.com/sathyarajv/MMM-OpenmapWeather) |SathyarajV |Display current weather as image based on the Openmap Weather API data with different formatting. |
|[MMM-OpenWeather24Hours](https://github.com/thobach/MMM-OpenWeather24Hours) |thobach |Shows weather information for the next 24 hours using the OpenWeather API. The idea of this module is to give you confidence on what to wear when you go outside / to work, or what transport mode you should take (in case you are a good weather-only biker). The hourly forecast gives you a good decision basis based on the weather condition at the times you go to work and return home. |
|[MMM-OpenWeatherForecast](https://github.com/Tom-Hirschberger/MMM-OpenWeatherForecast) |Tom-Hirschberger |Displays current, hourly and daily forecast information using data from the OpenWeather One Call API. |
|[MMM-OpenWeatherMapForecast](https://github.com/MarcLandis/MMM-OpenWeatherMapForecast) |MarcLandis |A weather module that displays current, hourly and daily forecast information using data from the OpenWeatherMap One Call API. |
|[MMM-PirateSkyForecast](https://github.com/b-reich/MMM-PirateSkyForecast) |b-reich |A weather module that displays current, hourly and daily forecast information using data from the pirateweather API. |
|[MMM-Pollen-FR](https://github.com/lekesako/MMM-Pollen-FR) |[lekesako](https://github.com/lekesako) |Display pollen.fr information for your FR region code. |
|[MMM-pollen](https://github.com/devduisburg/MMM-pollen) |devduisburg |Display 2 day pollen forecast based on DWD geoserver data. |
|[MMM-Pollen](https://github.com/vincep5/MMM-Pollen) |vincep5 |Display pollen.com information for your US zipcode. |
|[MMM-ProfileAndWeatherAlerts](https://github.com/kurtern84/MMM-ProfileAndWeatherAlerts) |[Kurtern84](https://github.com/kurtern84) |A module  that shows profile picture (optional), name (optional) and shows extream weather warnings from metalerts 2.0 (Yr.no.). |
|[MMM-PurpleAir](https://github.com/ajones/MMM-PurpleAir) |[ajones](https://github.com/ajones) |Display air quality sensor data from [Purple Air](https://www2.purpleair.com). |
|[MMM-PWSWeather](https://github.com/msimon360/MMM-PWSWeather) |msimon360 |A Weather module and standalone provider for a Personal Weather Station at [Weather Underground](https://www.wunderground.com). |
|[MMM-rain-forecast](https://github.com/spoturdeal/MMM-rain-forecast) |Carl |Graphical rain forecast for the Netherlands. Superfast with scalable vector graphics in desired color. |
|[MMM-RAIN-MAP](https://github.com/jalibu/MMM-RAIN-MAP) |jalibu & KristjanESPERANTO |A rain radar map based on OpenStreetMap. Multiple location markers, option for alternating positions and zoom levels. |
|[MMM-rainfc](https://github.com/73cirdan/MMM-rainfc) |cirdan |2 hour Dutch rain forecast graph based on Buienradar. |
|[MMM-RainForecast-FR](https://github.com/tttooommm56/MMM-RainForecast-FR) |[tttooommm56](https://github.com/tttooommm56) |Graphical and textual rain forecast for France. |
|[MMM-RainForecast](https://github.com/jupadin/MMM-RainForecast) |jupadin |Show rain forecast weather maps based on OpenStreeMap. Highlight multiple points of interest with colored markers. |
|[MMM-RainRadarDWD](https://github.com/realoliwer/MMM-RainRadarDWD) |Oliwer |Rain radar map for Germany, based on data from DWD, Openstreet Map and Bright Sky |
|[MMM-RBB-Weather](https://github.com/nkl-kst/MMM-RBB-Weather) |nkl-kst |Display RBB weather data. |
|[MMM-RecentRainfall](https://github.com/vincep5/MMM-RecentRainfall) |vincep5 |Display recent US rainfall with a small map of your state. |
|[MMM-Regenradar](https://github.com/Linas1234/MMM-Regenradar) |Linas1234 |Rain radar for locations in Germany. The weather dates were provided by [Morgenwirdes](https://morgenwirdes.de). |
|[MMM-RemoteTemperature](https://github.com/balassy/MMM-RemoteTemperature) |[balassy](https://github.com/balassy) |Displays the temperature from a remote sensor that is capable to POST the measured value through HTTP protocol in JSON. |
|[MMM-RiverWatch](https://github.com/TouaregWarrior/MMM-RiverWatch) |[TouaregWarrior](https://github.com/TouaregWarrior) |Displays nearby river levels and flood warnings in England. |
|[MMM-RunningForecast](https://github.com/supermem613/MMM-RunningForecast) |supermem613 |Displays running forecasts from weather.com. |
|[MMM-SevereWeatherAlerts](https://github.com/syntosys-101/MMM-SevereWeatherAlerts) |syntosys-101 |Displays forecast for today and 3 days with added severe weather warnings. |
|[MMM-SnowDay](https://github.com/matthew-burley/MMM-SnowDay) |mat |Displays the percentage chance of getting a snow day tomorrow for a provided postal code. |
|[MMM-SnowForecast](https://github.com/howardctrichards/MMM-SnowForecast) |howard3718 |Display snow-forecast.com or mountain-forecast.com forecasts. |
|[MMM-SwissAlpLakes](https://github.com/lbartk/MMM-SwissAlpLakes) |[lbartk](https://github.com/lbartk) |Customized module for displaying water temperature in Swiss lakes based on updated API. |
|[MMM-SwissLakeTemperature](https://github.com/roufri/MMM-SwissLakeTemperature) |[roufri](https://github.com/roufri) |Display the water temperature of a Swiss lake at a given point. |
|[MMM-SwissSmartUrbanHeatMap](https://github.com/git-pesche/MMM-SwissSmartUrbanHeatMap) |git-pesche |Allows you to view climatic data from stations of the measuring network [Smart Urban Heat Map Bern](https://smart-urban-heat-map.ch) (temperature & humidity). |
|[MMM-TAF](https://github.com/imperian/MMM-TAF) |imperian |Display METAR and TAF data for airports world-wide. |
|[MMM-Temperature](https://github.com/Tom-Hirschberger/MMM-Temperature) |[Tom-Hirschberger](https://github.com/Tom-Hirschberger) |Display tempature, humdity, and more of DHT11, DHT22, BMT280, HTU21, DS18B20 or other sensors. |
|[MMM-TemperatureRadar](https://github.com/sanghviharshit/MMM-TemperatureRadar) |[sanghviharshit](https://github.com/sanghviharshit) |Displays temperature readings from multiple rooms in a radar chart. Integrates with Home Assistant to show real-time temperature data. |
|[MMM-TempestWeather](https://github.com/dwburger/MMM-TempestWeather) |[D.W. Burger](https://github.com/dwburger) |Displays real-time weather observations and a five-day forecast from a WeatherFlow Tempest personal weather station. |
|[MMM-TideChartSVG](https://github.com/zchadick/MMM-TideChartSVG) |zchadick |Lightweight tide-charts based on NOAA data. Shows recent observations, astronomical forecasts, and potential surge-based predictions. |
|[MMM-UKMOWeatherWarnings](https://github.com/maloakes/MMM-UKMOWeatherWarnings) |maloakes |Display weather warnings for the UK issued by UK Met Office. |
|[MMM-UKTide](https://github.com/Captsi/MMM-UKTide) |Captsi |Display tidal data in British Isles with free data from UKHO/Admiralty. |
|[MMM-uv-index](https://github.com/thariq-shanavas/MMM-uv-index) |thariq-shanavas |Displays UV Index from openweathermap.org OneCall API 3.0. |
|[MMM-UVIndex](https://bitbucket.org/rsperezn/mmm-uvindex) |rsperezn |Displays the current and forecasted UV Index for a given location given its longitude and latitude. It requires a free API token from <https://www.openuv.io/>. |
|[MMM-VigiCrues](https://github.com/grenagit/MMM-VigiCrues) |Grena |Display the last value of water level at a station in the Vigicrues network in France. |
|[MMM-VigilanceMeteoFrance](https://github.com/grenagit/MMM-VigilanceMeteoFrance) |Grena |Display the current level of vigilance of weather phenomena and associated risks for France. |
|[MMM-Vindsiden](https://github.com/erikmohn/MMM-Vindsiden) |erikmohn |Display weather data from weather stations available at vindsiden.no (Norway). |
|[MMM-Weather-Now](https://github.com/nigel-daniels/MMM-Weather-Now) |[nigel-daniels](https://github.com/nigel-daniels) |Simple clean display of the weather now, designed to go with MMM-3Day-Forecast. |
|[MMM-Weather-SMHI-Hourly](https://github.com/Menturan/MMM-Weather-SMHI-Hourly) |[Menturan](https://github.com/Menturan) |Displays weather from Swedish SMHI hourly. |
|[MMM-WeatherAlerts](https://github.com/gjonesme/MMM-WeatherAlerts) |gjonesme |Displays active weather alerts provided by [OpenWeatherMap's onecall API](https://openweathermap.org/api/one-call-3#listsource). |
|[MMM-WeatherBackground](https://github.com/BrianHepler/MMM-WeatherBackground) |[Brian Hepler](https://github.com/BrianHepler) |Dynamically loaded weather image background from Unsplash. This is a plugin of other weather modules. |
|[MMM-WeatherChart](https://github.com/mtatsuma/MMM-WeatherChart) |[mtatsuma](https://github.com/mtatsuma) |Display a weather forecast chart using [OpenWeather](https://openweathermap.org) API and [Chart.js](https://www.chartjs.org), an open-source library to plot data on charts. |
|[mmm-weatherchart](https://github.com/paphko/mmm-weatherchart) |paphko |Display a weather diagram provided by yr.no. |
|[MMM-WeatherClock](https://github.com/TouaregWarrior/MMM-WeatherClock/) |[TouaregWarrior](https://github.com/TouaregWarrior) |A compact clock and current temperature display. |
|[MMM-WeatherDependentClothes](https://github.com/fruestueck/MMM-WeatherDependentClothes) |[fruestueck](https://github.com/fruestueck) |Display clothing depending on the weather forecast and your personal preferences. |
|[MMM-WeatherEffects](https://github.com/cgillinger/MMM-WeatherEffects) |cgillinger |Adds dynamic weather-based effects to your mirror. |
|[MMM-WeatherGraph](https://github.com/FlatPepsi17/MMM-WeatherGraph) |FlatPepsi |Weather forecast with rain & temp graphs. Lots of options to turn on & off. Data from OpenWeatherMap API. |
|[MMM-WeatherHero](https://github.com/ago1776/MMM-WeatherHero) |ago1776 |Hero weather card: large condition icon overlapping the temperature, right-aligned location header and a horizontal 5-day forecast. Ships MIT Meteocons, supports custom icon packs. Requires a free OpenWeather API key. |
|[MMM-WeatherHourlyByDay](https://github.com/dWoolridge/MMM-WeatherHourlyByDay) |[dWoolridge](https://github.com/dWoolridge) |Displays an hourly forecast table for multiple days. Allows you to specify what hours of the day to include and which forecast components will be displayed. |
|[MMM-WeatherOrNot](https://github.com/mykle1/MMM-WeatherOrNot) |Mykle1 |Squeeze or stretch it. Watch it respond by reformatting itself. Fully customizable. Contrary to the description in the README, the DarkSky API is not used.  |
|[MMM-WeatherOutfit](https://github.com/Lavve/MMM-WeatherOutfit) |Lavve |Presents appropriate outfit depending on current outside temperature received from Otto Paulsen's outstanding [MQTT module](https://github.com/ottopaulsen/MMM-MQTT). |
|[MMM-WetterOnline](https://github.com/bogenpirat/MMM-WetterOnline) |bogenpirat |Display weather data from WetterOnline. |
|[MMM-WetterRadarSuedwest](https://github.com/IoT-Coder/MMM-WetterRadarSuedwest) |IoT-Coder |Showing rain-radar, lightning, stormcells and warnings in a map-area of interest. |
|[MMM-WH2600](https://github.com/st3v0rr/MMM-WH2600) |[st3v0rr](https://github.com/st3v0rr) |This module integrates a WH2600 System to display several statistics like temperature and humidity for all registered sensors, wind data, UV index and rain data. |
|[MMM-WorldTides](https://github.com/yawnsde/MMM-WorldTides) |yawns |Displays low and high water time predictions for a given tide station, derived from worldtides.info. |
|[MMM-YandexWeather](https://github.com/igor-semenov/MMM-YandexWeather) |[igor-semenov](https://github.com/igor-semenov) |Displays current weather and short forecast using [Yandex Weather API v3](https://yandex.ru/dev/weather/). |
|[MMM-YrMeteogram](https://github.com/andreakn/MMM-YrMeteogram) |andreakn |Displays weather forecast from [Yr](https://www.yr.no). in image form (SVG) Yr is a weather service from the Norwegian Broadcasting Corporation and the Norwegian Meteorological Institute. |
|[MMM-YrNow](https://github.com/Yr/MMM-YrNow) |Yr |The official Yr Nowcast module for MagicMirror², which displays data from [Yr](https://www.yr.no). Nowcast data is only available for some Norwegian locations covered by the Norwegian weather radars. Yr is a weather service from the Norwegian Broadcasting Corporation and the Norwegian Meteorological Institute. |
|[MMM-YrThen](https://github.com/fmandal/MMM-YrThen) |fmandal |Displays weather forecast from [Yr](https://www.yr.no). Yr is a weather service from the Norwegian Broadcasting Corporation and the Norwegian Meteorological Institute. |

### Weather Themes

Beginning with MagicMirror² v2.35.0, we can create and use themes for the weather module. This is a major advantage for developers who only want to customize the design of existing modules: they can focus on design instead of building a new module and handling provider fetching/implementation. Since the core already includes many providers, creating a theme is often the better option than creating a new module.

|Title |Maintainer |Description |
|:-|:-:|:-|
|[MMT-WeatherOneTheme](https://github.com/KristjanESPERANTO/MMT-WeatherOneTheme) |KristjanESPERANTO |Weather module theme which adds a compact badge-based style and enables multiple icon sets (some sets are animated). |
|[MMT-WeatherSkycons](https://gitlab.com/khassel/MMT-WeatherSkycons) |[karsten13](https://gitlab.com/karsten13) |Weather module theme which uses [skycons](https://github.com/maxdow/skycons). |

### Outdated Modules

List of modules that are abandoned, deprecated, not working, or that are obsolete.

|Title |Maintainer |Description |State |
|:-|:-:|:-|:-|
|[MMM-Admin-Interface](https://github.com/ItayXD/MMM-Admin-Interface) |ItayXD |An interface to manage your MagicMirror. |Abandoned. No updates since years. But may still work. |
|[MMM-AC-aseag](https://github.com/j-hiller/MMM-AC-aseag) |[j-hiller](https://github.com/j-hiller) |Displays departures for ASEAG busses in Aachen, Germany. |Deprecated. API seems not to work anymore, repository is unmaintained, old `request` dependency. |
|[MMM-AirQuality](https://github.com/CFenner/MMM-AirQuality) |CFenner |Display the air quality index for a certain location. |Abandoned. Repo has been archived at 2026-11-09. |
|[MMM-alertRsensoralerts](https://github.com/sqall01/MMM-alertRsensoralerts) |sqall01 |Displays alertR sensor alerts on the mirror. |Abandoned. No updates since years. But may still work. |
|[MMM-alexa](https://github.com/sakirtemel/MMM-alexa) |sakirtemel |Amazon Alexa integration with using JavaScript only. |Abandoned. No longer works, no reactions to issues and no updates since years. |
|[MMM-AlexaControl](https://github.com/JosefJantzen/MMM-AlexaControl) |JosefJantzen |The MMM-AlexaControl module allows you to control your Mirror with Alexa (every device that support Wemos devices). You can turn it on and off, change the page and send notifications to other modules. |Abandoned. No longer works. Repo has been archived at 2025-07-15. |
|[MMM-AlexaOnOff](https://github.com/shbatm/MMM-AlexaOnOff) |shbatm |Simple Mirror Control from External Home Assistant (Alexa/Google Home/HASS.io). |Abandoned. Doesn't work anymore. |
|[MMM-Astronauts](https://github.com/mykle1/MMM-Astronauts) |Mykle1 |A rotation of astronauts that are currently in space and the spacecraft they are on. |Abandoned. No reactions to issues since years. Missing instructions to install dependency 'request'. |
|[MMM-AT-Bus](https://github.com/byronxlg/MMM-AT-Bus) |byronxlg |Displays arrival time in minutes or scheduled arrival for a selected bus or stop in Auckland, NZ. |Abandoned. No longer works. Repo has been archived at 2026-09-21. |
|[MMM-ATM](https://github.com/mykle1/MMM-ATM) |Mykle1 |Another Trivia Module? Really? |Abandoned. Developer is no longer active. Missing instructions to install dependency 'request'. |
|[MMM-awesome-alexa](https://github.com/dolanmiu/MMM-awesome-alexa) |dolanmiu |Easy, hands free Amazon Alexa integration; activated, simply by saying "Alexa". |Abandoned. No reactions to issues since years. The documentation currently available does not work any more ([#3398](https://github.com/MagicMirrorOrg/MagicMirror/issues/3398)). |
|[MMM-bunq](https://github.com/choffmann/MMM-bunq) |choffmann |Display your bunq account balance. |Abandoned. No reaction to PRs since years. |
|[MMM-BMI](https://github.com/mykle1/MMM-BMI) |Mykle1 |Body Mass Index Calculator. For those seeking separation or divorce. |Abandoned. Developer is no longer active. Missing instructions to install dependency 'request'. |
|[MMM-BMW-CC](https://github.com/mykle1/MMM-BMW-CC) |Mykle1 |Weather designed for bottom bar position, now using the ClimaCell API. |Abandoned. The API endpoint changed. This module needs updated, but the author is inactive. |
|[MMM-BMWConnected](https://github.com/jannekalliola/MMM-BMWConnected) |jannekalliola |Displays information about your BMW from the BMW Connected Drive API. |Abandoned. No longer works. Successor is MMM-MyBMW. Repo has been archived at 2024-04-05. |
|[MMM-BMW-DS](https://github.com/mykle1/MMM-BMW-DS) |Mykle1 |Weather designed for bottom bar position. |Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-BMW-OW](https://github.com/mykle1/MMM-BMW-OW) |Mykle1 |Weather designed for bottom bar position, now using the OpenWeather API. |Abandoned. No reactions to issues since years. Missing instructions to install dependency 'request'. |
|[MMM-BurnIn](https://github.com/werthdavid/MMM-BurnIn) |werthdavid |Flicker the whole screen to prevent a burn-in effect on your display. |Abandoned. Repo has been archived at 2026-12-22. |
|[MMM-BoschSmartHome](https://github.com/jalibu/MMM-BoschSmartHome) |jalibu |A client interface for the Bosch Smart Home System. Supports rooms, Window/Door contacts, Room Climate Controls, Thermostats, Twinguards, Visualization of Temperature, Humidity and Purity, Bosch Home Connect Dishwashers, Philips Hue Bridge. |Unmaintained. Developer is no longer active. |
|[MMM-Button](https://github.com/ptrbld/MMM-Button) |[PtrBld](https://github.com/ptrbld) |Use a button to hide or show different modules via a broadcast message. |Abandoned. No updates since years. Doesn't work anymore. |
|[calendar_monthly](https://github.com/KirAsh4/calendar_monthly) |KirAsh4 |Display a compact monthly calendar view. |Abandoned. No updates since years. But may still work. |
|[MMM-CalendarWeek](https://github.com/heskja/MMM-CalendarWeek) |heskja |Display a weekly (n days) calendar view. |Abandoned. Developer is no longer active. Doesn't work anymore. |
|[MMM-CARDS](https://github.com/mykle1/MMM-CARDS) |Mykle1 |Play 5 Card Stud Poker against your mirror. |Abandoned. Developer is no longer active. Missing instructions to install dependency 'request'. |
|[MMM-Census](https://github.com/mykle1/MMM-Census) |Mykle1 |World Population and demographics, by age and sex, or by individual country. 1950 - 2100. |Abandoned. The API endpoint changed. There is a PR to fix that, but the author is inactive. |
|[MMM-Chess-Daily](https://github.com/nout-kleef/MMM-Chess-Daily) |[nout-kleef](https://github.com/nout-kleef) |Display your chess.com games on your mirror (chess skills optional!). |Abandoned. Repo has been archived at 2026-02-14. |
|[MMM-chuck-joke](https://github.com/bunnymc/MMM-chuck-joke) |bunnymc |A module that displays randomly one of ~600 Chuck Norris jokes. |Abandoned. No updates since years. But may still work. |
|[MMM-Climacell-Hourly](https://github.com/mykle1/MMM-Climacell-Hourly) |Mykle1 |Hourly weather designed for bottom bar position using the Climacell API. |Abandoned. Developer is no longer active. Missing instructions to install dependency 'request'. |
|[MMM-Cocktails](https://github.com/mykle1/MMM-Cocktails) |Mykle1 |How to make all kinds of mixed drinks - Instructions, ingredients and images. |Abandoned. No reactions to issues since years. Missing instructions to install dependency 'request'. |
|[MMM-Coinbase](https://github.com/mlbonniec/MMM-Coinbase) |mlbonniec |Display your Bitcoin Coinbase balance. |Abandoned. Repo has been archived at 2023-07-26. |
|[MMM-COVID19](https://github.com/bibaldo/MMM-COVID19) |bibaldo |Keep track of Corona Virus (COVID-19) cases via rapidapi API. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[MMM-covid19](https://github.com/0m4r/MMM-covid19) |0m4r |Live covid19 numbers provided via <https://covid19api.com/>. |Deprecated. API no longer works. |
|[MMM-COVID19-AMPEL](https://github.com/magic21nrw/MMM-COVID19-AMPEL) |magic21nrw |German Ampel for Incidence Value for your City. |Deprecated. API no longer works. |
|[MMM-Covid19-Vaccination](https://github.com/fhinder/MMM-Covid19-Vaccination) |fhinder |Keep track of the covid19 vaccination progress for Germany/German states. |Obsolete, no new data since 2022-04-27. |
|[MMM-covid19uk-stats](https://github.com/blighter/MMM-covid19uk-stats) |blighter |This module displays a table of the 5 latest statistics for COVID-19 New Vaccinations as published by the UK Government. |Obsolete, no new data since 2022-05-20. |
|[MMM-CountDown](https://github.com/boazarad/MMM-CountDown) |boazarad |Display a count down to a date/event. |Abandoned. No reactions to issues since years. Seems not to work anymore. Try MMM-CountDown by daterrell instead. |
|[MMM-cryptocoin](https://github.com/kodejak/MMM-cryptocoin) |kodejak |A module that displays one or more cryptocoins e.g. BTC, ETC, DASH, ... |Abandoned. No updates since years. But may still work. |
|[MMM-DailyAlarm](https://github.com/eouia/MMM-DailyAlarm) |eouia |Daily recurrent event alarms. |Abandoned. Repo has been archived at 2020-06-10. |
|[MMM-darksky-hourly](https://github.com/jacquesCedric/MMM-darksky-hourly) |JacquesCedric |Hourly weather and precipitation pulled from DarkSky. |Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-DarkSkyRadar](https://github.com/vincep5/MMM-DarkSkyRadar) |vincep5 |Display a radar map from DarkSky. |Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-DarkSkyForecast](https://github.com/jclarke0000/MMM-DarkSkyForecast) |jclarke0000 |A weather module that displays current, hourly and daily forecast information using data from the Dark Sky API. |Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-Discogs](https://github.com/mboskamp/MMM-Discogs) |mboskamp |Display a random release from your [discogs.com](https://www.discogs.com) music collection. |Abandoned. Repo has been archived at 2022-08-26. |
|[MMM-DogBrew](https://github.com/phpwun/MMM-Dogbrew) |phpwun |Rewrite of MMM-Brewdog, using new API and more info. |Outdated. Doesn't work anymore. Issues are disabled in the repo. |
|[MMM-Domoticz-ext](https://github.com/goedh452/MMM-Domoticz-ext) |goedh452 |A highly configurable module for displaying domoticz information and performing actions on Domoticz. |Abandoned. Repo has been archived at 2023-07-05. |
|[MMM-Dreambox](https://github.com/Ax-LED/MMM-Dreambox) |Ax-LED |Connect a Dreambox or a Enigma2 Receiver (like VU or VU+) to MagicMirror² and stream stations via omxplayer. |omxplayer has been deprecated since 2020. |
|[MMM-Dribbble](https://github.com/marcobiedermann/MMM-dribbble) |marcobiedermann |Display the latest popular [dribbble](https://dribbble.com) shots. |Abandoned. Repo has been archived at 2023-10-24. |
|[MMM-DropboxWallpaper](https://github.com/Mong-ni/MMM-DropboxWallpaper) |Mong-ni |Show photos from `Dropbox` as wallpaper. |Successor is MMM-DropboxPictures. |
|[MMM-DublinRTPI](https://github.com/galaktor/MMM-DublinRTPI) |[galaktor](https://github.com/galaktor) |Customisable real-time stop data for Dublin Bus, Luas and IrishRail stops. |Abandoned. Developer is no longer active. Doesn't work anymore. |
|[MMM-EARTH](https://github.com/mykle1/MMM-EARTH) |Mykle1 |Watch the sunlit side of Earth as it rotates. |Abandoned. Developer is no longer active. Missing instructions to install dependency 'request'. |
|[MMM-EARTH-Live](https://github.com/mykle1/MMM-EARTH-Live) |Mykle1 |Live video of the Earth from the International Space Station. |Abandoned. The URL to fetch the video doesn't work anymore. The author is inactive. |
|[MMM-Earthquake](https://github.com/mykle1/MMM-Earthquake) |Mykle1 |The probability of an earthquake in your city. You'll be surprised! |Deprecated. API is disabled. |
|[email-mirror](https://github.com/ronny3050/email-mirror) |ronny3050 |Display incoming emails. |Abandoned. No updates since years. But may still work. |
|[MMM-EOL](https://github.com/mykle1/MMM-EOL) |Mykle1 |The Encyclopedia of Life. |Abandoned. Developer is no longer active. Missing instructions to install dependency 'request'. |
|[MMM-Events](https://github.com/mykle1/MMM-Events) |Mykle1 |Upcoming events in your city. Concerts, Performances, Comedy Shows, Sporting Events, Theatre, Exhibits, Art Galleries, Museums, Festivals, Food & Drink and many more. |Deprecated. Eventful API discontinued. This module needs updated. |
|[MMM-FAA-Delay](https://github.com/nigel-daniels/MMM-FAA-Delay) |nigel-daniels |Display information published by the FAA on delays and weather conditions at some US airports. |Deprecated. API changed (look at issue 3). |
|[MMM-Face-Multi-User-Recognition-SMAI](https://github.com/jimbydude/MMM-Face-Multi-User-Recognition-SMAI) |[jimbydude](https://github.com/jimbydude) |This is a fork of Ebens module above. This version can handle multi-user and uses MMM-Face-Reco-DNN to hide/show modules based on user logged in. |Abandoned. No updates since years. Seems not to work anymore. |
|[MMM-Facial-Recognition-OCV3](https://github.com/normyx/MMM-Facial-Recognition-OCV3) |normyx |Modified version of MMM-Facial-Recognition that works with OpenCV 3.3+, where training tools is merge in one project and code simplifications. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[MMM-fbPageCounter](https://github.com/eouia/MMM-fbPageCounter) |eouia |'Likes' counter of Facebook page. |Abandoned. Repo has been archived at 2022-06-20. |
|[MMM-FiElectricityPrice](https://github.com/jannekalliola/MMM-FiElectricityPrice) |jannekalliola |Display Finnish electricity prices from Nord Pool. |Deprecated. Repo has been archived at 2024-10-30. Use [MMM-EUElectricityPrice](https://github.com/late4marshmellow/MMM-EUElectricityPrice)  instead. |
|[MMM-fitbit](https://github.com/SVendittelli/MMM-fitbit) |SVendittelli |Display your Fitbit statistics. |Abandoned. Repo has been archived at 2026-08-21. |
|[MMM-FMI](https://github.com/mykle1/MMM-FMI) |Mykle1 |Find My iPhone tells you the location of your iPhone and sends loud, beeping tones, even when muted. |Deprecated and abandoned. Doesn't work with currunt devices and maintainer isn't active anymore. |
|[mmm-food2fork-recipes](https://github.com/spectroman/mmm-food2fork-recipes) |Spectroman |Fetches one recipe type per day from food2fork API and display as a small menu. |Deprecated. food2fork API isn't reachable anymore. |
|[MMM-forecast-io](https://github.com/dmcinnes/MMM-forecast-io) |dmcinnes |Display weather based on forecast API (DarkSky). |Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-GoogleAssistant](https://github.com/gauravsacc/MMM-GoogleAssistant) |gauravsacc |Google Assistant integration using python library. Activated using hotword 'Ok Google'. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[MMM-Glance](https://github.com/eouia/MMM-Glance) |eouia |Show specific module(s) and hide others for a some time by notification or command. |Archived. Repo has been archived at 2020-06-10. |
|[MMM-GoogleShoppingList](https://github.com/Gismo150/MMM-GoogleShoppingList) |Gismo150 |Display a Google shoppinglist items. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[MMM-GPSWeather](https://github.com/mochman/MMM-GPSWeather) |mochman |Display weather from a self-updated GPS Location. |Abandoned. Repo has been archived at 2022-02-27. |
|[MMM-GyeonggiBus](https://github.com/iceship/MMM-GyeonggiBus) |iceship |Gyeonggi-Do, South Korea Bus Location ETA Time, Remaining Seat information. |Abandoned. Repo has been archived at 2026-07-29. |
|[Hello-Lucy](https://github.com/mykle1/Hello-Lucy) |Mykle1 |Hide/Show individual modules and pages of modules with custom audio responses that you create. |Abandoned. No reactions to issues since years. The installation instructions do not work with up-to-date systems. |
|[MMM-Hello-Mirror](https://github.com/Matzefication/MMM-Hello-Mirror) |Matzefication |Voice-Control module based on Google Speech Recognizer (annyang). Send a notification to all other modules on voice detection. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[mm-hide-all](https://github.com/masters1222/mm-hide-all) |masters1222 |Hide all modules on your screen. |Abandoned. No updates since years. But may still work. |
|[MMM-HomeAssistantDisplay](https://github.com/wonderslug/MMM-HomeAssistantDisplay) |wonderslug |Displays information from Home Assistant using Home Assistant Templates to render any HTML you want for the module. Includes support for Material Design Icons, Websockets for fast updating, and auto reconnect on Home Assistant restarts. Allows you to show or hide a whole module based on a Home Assistant Template as well. |Abandoned. Repo has been archived at 2026-12-13. |
|[MMM-Homematic-Thermostats](https://github.com/spitzlbergerj/MMM-Homematic-Thermostats) |spitzlbergerj |Shows values from HomeMatic smart home radiator and wall thermostats. |Abandoned. Repo has been archived at 2026-03-18. |
|[MMM-Hover](https://github.com/dancj/MMM-Hover) |dancj |Connects to HoverLabs hover gesture detector and can raise notifications on swipes and taps. |Abandoned. No updates since years. But may still work. |
|[MMM-HTTPRequestDisplay](https://github.com/Eunanibus/MMM-HTTPRequestDisplay) |Eunanibus |Display XML data from a HTTP response. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[iFrame](https://github.com/desertblade/iFrame) |desertblade |A simple way to add an iFrame of any web content. |Abandoned. Repo has been archived at 2019-03-08. |
|[MMM-iFrame](https://github.com/alberttwong/MMM-iFrame) |alberttwong |A simple way to add an iFrame of any web content. Supports multiple URLs and will rotate between them. Works with static pages or streams like Nest Cam, D-Link Cameras, Twitch.tv, YouTube and more. |Abandoned. Repo has been archived at 2024-18-24. |
|[MMM-Instagram](https://github.com/kapsolas/MMM-Instagram) |kapsolas |Load the images from a users Instagram feed. The images are displayed on the mirror and animated. API key required. |Deprecated. Doesn't work anymore. Checkout issue 17. |
|[MMM-ISS](https://github.com/mykle1/MMM-ISS) |Mykle1 |Know when the International Space Station is visible from your location. Can be seen with the naked eye. |Abandoned. Developer is no longer active. Missing instructions to install dependency 'request'. |
|[MMM-json-feed](https://github.com/amcolash/MMM-json-feed) |amcolash |Display data from any JSON source. |Deprecated. Repo has been archived at 2020-08-03. |
|[MMM-Koket-by-Sodexo](https://github.com/Alvinger/MMM-Koket-by-Sodexo) |Alvinger |Replaced by MMM-Mashie-Skolmat! Show school lunch menus from Köket by Sodexo (based on MMM-Skolmaten with different source for menus). |Abandoned. Repo has been archived at 2020-12-10. |
|[MMM-Launch](https://github.com/mykle1/MMM-Launch) |Mykle1 |Ever wonder just how often mankind is launching things into space? Once a year? Twice? WRONG! On a daily basis. Often, several times a day! Don’t believe it? Neither did I. |Abandoned. Developer is no longer active. Missing instructions to install dependency 'request'. |
|[MMM-LibrespotJava](https://github.com/l3d00m/MMM-LibrespotJava) |l3d00m |Display the song you are currently streaming on your [Librespot Java](https://github.com/librespot-org/librespot-java) Spotify Speaker. |Abandoned. Repo has been archived at 2023-10-01. |
|[MMM-LICE](https://github.com/mykle1/MMM-LICE) |Mykle1 |Live International Currency Exchange. |Abandoned. No reactions to issues since years. Missing instructions to install dependency 'request'. |
|[MMM-LocalTransport](https://github.com/CFenner/MMM-LocalTransport) |CFenner |Display the next public transport connections for a certain route. |Abandoned. Repo has been archived at 2026-11-09. |
|[MMM-Lottery](https://github.com/mykle1/MMM-Lottery) |Mykle1 |Display truly random lottery numbers, coinciding with many International lotteries. |Abandoned. Developer is no longer active. Missing instructions to install dependency 'request'. |
|[MMM-Lunartic](https://github.com/mykle1/MMM-Lunartic) |Mykle1 |Up to the minute information about our Lunar partner, with a splash of EyeCandy, to boot! |Deprecated. Doesn't work anymore (API is down). |
|[MMM-MARS](https://github.com/mykle1/MMM-MARS) |Mykle1 |Mars Exploration Rover missions. |Abandoned. No reactions to issues since years. Missing instructions to install dependency 'request'. |
|[MMM-MercedesMe](https://github.com/ashishtank/MMM-MercedesMe) |ashishtank |Displays EV/Fuel status and Range of Mercedes cars. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[MMM-MinecraftStatus](https://github.com/ralberth/MMM-MinecraftStatus) |ralberth |Player status of Minecraft server. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[mmm-moon-phases](https://github.com/spectroman/mmm-moon-phases) |spectroman |Show an image of the current moon phase. |Abandoned. Repo has been archived at 2023-10-16. |
|[motiondetector](https://github.com/alexyak/motiondetector) |alexyak |Camera based motion detector. |Abandoned. No reactions to issues since years. No installation instructions. |
|[MMM-MPD](https://github.com/timjong93/MMM-MPD) |timjong93 |Uses MPD to show the state and playlist of your music player. |Abandoned. No reactions to issues since years. Seems not to work anymore. Use MMM-Mopidy-MPD instead. |
|[MMM-MPR121](https://github.com/PatriceG/MMM-MPR121) |PatriceG |Connects multiple touch (capacitive) buttons via a MPR121 touch controller to send notifications to other modules (based on MMM-Buttons). |Abandoned. Maintainer no longer supports this module. Seems not to work anymore. Use MMM-Mopidy-MPD instead. |
|[mm-music-player](https://github.com/AlexDespain01/mm-music-player) |AlexDespain01 |Simple player to play your music. |Abandoned. No reactions to issues since years. No installation instructions. It no longer seems to work. |
|[MMM-mvgmunich](https://github.com/mrVragec/MMM-mvgmunich) |mrVragec |Displays the public transport information for Munich - Germany. |Abandoned. Doesnt' work anymore. No reactions to issues and PRs since years. |
|[MMM-MyMinecraft](https://github.com/framboise-pi/MMM-MyMinecraft) |[framboise-pi](https://github.com/framboise-pi) |Displays Minecraft server(s) informations. |Abandoned. Doesnt' work anymore. No reactions to issues and PRs since years. |
|[MMM-MySenseHat](https://github.com/framboise-pi/MMM-MySenseHat) |[framboise-pi](https://github.com/framboise-pi) |Raspberry Pi SenseHat Module. Show sensors values, display pixelart and more. |Abandoned. Seems not to work anymore. No reactions to issues and PRs since years. |
|[MMM-nagios](https://github.com/qistoph/MMM-nagios) |qistoph |A MagicMirror² Module for Nagios. |Abandoned. Repo has been archived at 2023-03-09. |
|[MMM-NASA](https://github.com/mykle1/MMM-NASA) |Mykle1 |Stunning imagery and information about your universe. Choose from a host of categories. Looks amazing on your mirror! |Abandoned. No reactions to issues since years. Missing instructions to install dependency 'request'. |
|[MMM-Netatmo](https://github.com/CFenner/MMM-Netatmo) |CFenner |Display your Netatmo in/outdoor weather station data. |Abandoned. Repo has been archived at 2026-11-09. |
|[MMM-Netatmo-Thermostat](https://github.com/overflOw11/MMM-Netatmo-Thermostat) |overflOw11 |Netatmo thermostat module. |Abandoned. No reactions to issues since years. API change and the author no longer has a Netatmo thermostat. |
|[MMM-NiceHash](https://github.com/mlbonniec/MMM-NiceHash) |mlbonniec |Display your NiceHash projected income and rigs highest temperature. |Abandoned. Repo has been archived at 2023-07-23. |
|[MMM-NJTransit](https://github.com/dimitrystd/MMM-NJTransit) |dimitrystd |Real-time bus tracking for NJ Transit. |Deprecated. Old API doesn't work anymore. There is a new API, but it's not clear if keys are available. 2023-12-01. |
|[MMM-OClock](https://github.com/eouia/MMM-OClock) |eouia |O-clock inspired by PolarClock Screensaver. |Abandoned. Repo has been archived at 2020-06-10. |
|[MMM-OpenSprinkler](https://github.com/johnny-co/MMM-OpenSprinkler) |johnny-co |Display OpenSprinkler lawn care station and programs. |Abandoned. No reactions to PRs and issues since years. Missing instructions to install dependency 'request'. |
|[MagicMirror-Olympia-Module](https://github.com/GHLasse/MagicMirror-Olympia-Module) |ghlasse |Display the medals for the summer olympics 2016. |Outdated: Only works for Rio 2016 Summer Olympics. |
|[MMM-PersonalConfig-Template](https://github.com/CFenner/MMM-PersonalConfig-Template) |CFenner |Module to version your personal config in a separate repository. |Abandoned. Repo has been archived at 2026-11-09. |
|[MMM-PilotWX](https://github.com/mykle1/MMM-PilotWX) |Mykle1 |Static or Rotating Weather for Pilots. International ICAO's. |Abandoned. No reactions to issues since years. Missing instructions to install dependency 'request'. |
|[MMM-PLOW](https://github.com/mykle1/MMM-PLOW) |Mykle1 |Pig Latin On Weather! Multiple views in a single module. Driven by Darksky API. |Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-Podcast](https://github.com/ptrbld/MMM-Podcast) |PtrBld |This module can show/hide a video downloaded from a Podcast or a private server (needs static file path). At the moment you can only display the video by clicking a button (use the MMM-Button module). |Deprecated. Doesn't work anymore. |
|[MMM-Podcast2](https://github.com/Ax-LED/MMM-Podcast2) |Ax-LED |This module can stream the video of 100 Sekunden Tagesschau by using omxplayer. It can be controlled by MM notification system. |omxplayer has been deprecated since 2020. |
|[MMM-Porcupine](https://github.com/SikandAlex/MMM-Porcupine) |SikandAlex |Picovoice Porcupine hotword detection, works with MMM-AssistantMk2. |Deprecated, since MMM-AssistantMk2 isn't working anymore. |
|[publika](https://github.com/alonsourbano/publika) |alonsourbano |Display local transport for different regions of Finland (Helsinki, Hämeenlinna, Joensuu, Jyväskylä, Kajaani, Kotka, Kouvola, Kuopio, Lahti, Lappeenranta, Mikkeli, Tampere, Oulu, Rovaniemi, Turku, Vaasa) |Abandoned. No reactions to issues since years. Missing instructions to install used dependency. API not working without API key anymore. |
|[MMM-Pull](https://github.com/mboskamp/MMM-Pull) |mboskamp |This module enables the user to pull updates for modules and/or MagicMirror² itself via Telegram commands. |Abandoned. Repo has been archived at 2022-08-26. |
|[MMM-Ping](https://github.com/CFenner/MMM-Ping) |CFenner |Display the mirrors connection status. |Abandoned. Repo has been archived at 2026-11-09. |
|[MMM-PIR](https://github.com/mboskamp/MMM-PIR) |mboskamp |Another PIR monitoring module that allows you to run custom scripts and integrates MMM-TelegramBot commands. |Abandoned. Repo has been archived at 2022-08-26. |
|[MMM-Pir](https://github.com/Coernel82/MMM-Pir) |Coernel82 |PIR module. No support. Try [MMM-Universal-Pir](https://gitlab.com/khassel/MMM-Universal-Pir) if you have any issues. |Abandoned. Repo has been archived at 2026-03-18. |
|[MMM-PIR-Sensor-Lite](https://github.com/grenagit/MMM-PIR-Sensor-Lite) |Grena |Managing monitor with PIR motion sensor (automatic standby when presence isn't detected). |Abandoned. Repo has been archived at 2024-01-10. There seems to be [an active fork](https://github.com/hervidero/MMM-PIR-Sensor-Lite), but the clone command has not yet been adapted. |
|[MMM-PIR-Sensor](https://github.com/MarcLandis/MMM-PIR-Sensor) |MarcLandis |This module can monitor a PIR motion sensor and put your mirror to sleep if nobody uses it. |Deprecated. The author no longer works on it. Try [MMM-Universal-Pir](https://gitlab.com/khassel/MMM-Universal-Pir) instead. |
|[MMM-quote-of-the-day](https://github.com/Sispheor/MMM-quote-of-the-day) |Sispheor |Show a random quote from an online collection of quotations by authors, celebrities, and newsmakers. Multi language supported. |Abandoned. Repo has been archived at 2026-06-24. |
|[MMM-RAIN-RADAR](https://github.com/jojoduquartier/MMM-RAIN-RADAR) |jojoDuQuartier |Displays a Precipitation Radar for your location. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[MMM-Remote-Control-Repository](https://github.com/MMRIZE/MMM-Remote-Control-Repository) |MMRIZE |Plugin for `MMM-Remote-Control` to update installable modules automatically. |Obsolete. MMM-Remote-Control now updates it's modules.json itself. |
|[MMM-Ring](https://github.com/DustinBryant/MMM-Ring) |DustinBryant |Displays a video stream of your Ring doorbell when someone rings your doorbell. |Abandoned. Repo has been archived at 2022-08-25. |
|[MMM-RKI-Covid19](https://github.com/fhinder/MMM-RKI-Covid19) |fhinder |RKI-Covid19 data for German counties. |Obsolete, no new data. |
|[MMM-Ruter](https://github.com/CatoAntonsen/MMM-Ruter) |CatoAntonsen |Display public transport information for Oslo and Akershus in Norway. |Abandoned. Repo has been archived at 2019-03-14. See [MMM-Entur-tavle](https://github.com/Arve/MMM-Entur-tavle) instead. |
|[MMM-SchoolLunch](https://github.com/SWhardfish/MMM-SchoolLunch) |SWhardfish |Displays today’s school lunch menu from [Matilda Platform](https://menu.matildaplatform.com/) for schools in Sweden. |Abandoned. Repo has been archived at 2026-07-29. |
|[MMM-ScottishPremierLeague](https://github.com/fewieden/MMM-ScottishPremierLeague) |fewieden |Display scottish premiere league standings. |Abandoned. Repo has been archived at 2020-05-09. See [MMM-MyStandings](https://github.com/dathbe/MMM-MyStandings) instead. |
|[MMM-SFMuniBusTimes](https://github.com/vikramraja1995/MMM-SFMuniBusTimes) |vikramraja1995 |Displays the ETA of San Francisco's MUNI Bus and Rail systems based on the given stops and routes. |Abandoned. The API used no longer works, there is a new API but the developer no longer seems to be active. |
|[MMM-ShoppingList](https://github.com/miguelrflor/MMM-ShoppingList) |miguelrflor |Display a shopping list and interact with it using MMM-GoogleAssistant. |Deprecated. MMM-GoogleAssistant doesn't work anymore. |
|[MMM-Simple-Swiper](https://github.com/Bee-Mar/MMM-Simple-Swiper) |Bee-Mar |Simple, multi-threaded interface for HC-SR04 ultra sonic sensors to be used with MMM-pages. |Abandoned. Repo has been archived at 2022-05-22. |
|[MMM-Slideshow](https://github.com/bryngo/MMM-Slideshow) |bryngo |Run a simple slideshow. |Abandoned. No updates since years. But may still work. |
|[MMM-Smappee](https://github.com/CFenner/MMM-Smappee) |CFenner |Integrate [Smappee](https://www.smappee.com)s smart home energy consumption monitor. |Abandoned. Repo has been archived at 2026-11-09. |
|[MMM-Sonos](https://github.com/CFenner/MMM-Sonos) |CFenner |Display the currently playing track of your Sonos system. |Abandoned. Repo has been archived at 2026-11-09. |
|[MMM-SORT](https://github.com/mykle1/MMM-SORT) |Mykle1 |Static Or Rotating Tides module. Replaces/combines MMM-SimpleTides and MMM-StaticTides. |Abandoned. No reactions to issues since years. Missing instructions to install dependency 'request'. |
|[MMM-SpaceLaunchNow](https://github.com/koxm/MMM-SpaceLaunchNow) |koxm |Show the previous and upcoming launches of any rocket, bases on SpaceLaunchNow API. |Deprecated. Doesn't work anymore. Successor is [MMM-TheSpaceDevs](https://github.com/AlexMNet/MMM-TheSpaceDevs). |
|[MMM-stib](https://github.com/danito/MMM-stib) |danito |Display the next transports for any given STIB (Brussel/Belgium) station. |Deprecated. API no longer works. Depends on deprecated module. Not recommended installation instructions (globally). Use module **MMM-stib2** instead. |
|[MMM-SunRiseSet](https://github.com/mykle1/MMM-SunRiseSet) |Mykle1 |More information than you ever wanted to know about the rising and setting of the sun. |Abandoned. No reactions to issues since years. Missing instructions to install dependency 'request'. Also, source has altered API. |
|[MMM-Surf](https://github.com/Privacywonk/MMM-Surf) |Privacywonk |A module that displays weather conditions, water temp, tides, and [Magicseaweed](https://magicseaweed.com) forecast for your favorite spot. |Deprecated. DarkSky API no longer works since 2023-03-31. |
|[MMM-swisstransport](https://github.com/Bangee44/MMM-swisstransport) |Bangee44 |Display train departures from your favourite train station. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[MagicMirror-Module-Template](https://github.com/roramirez/MagicMirror-Module-Template) |roramirez |Module to help developers to start building their own modules for the MagicMirror². |No changes since years. It's not a good start anymore. Use [MMM-Template](https://github.com/Dennis-Rosenbaum/MMM-Template) instead. |
|[MMM-TiHimawari8Earth](https://github.com/zhouxichun/MMM-TiHimawari8Earth) |[Zhouxichun](https://github.com/zhouxichun) |Fetch earth live image form Himawari #8 geostationary satellite and display images on screen. |Abandoned. No reactions to issues. Seems not to work anymore. |
|[MMM-tns](https://github.com/JulienPeloton/MMM-tns) |[JulienPeloton](https://github.com/JulienPeloton) |Display latest new astronomical transients from [TNS](https://wis-tns.weizmann.ac.il) such as supernova candidates. |Deprecated. API no longer works without authentication. Module needs to implement this. |
|[MMM-Trakt](https://github.com/Kiina/MMM-trakt) |Kiina |Display your upcoming Shows from your [trakt.tv](https://trakt.tv) account. |Abandoned. Repo has been archived at 2026-09-06. |
|[magic-mirror-voice](https://github.com/whyjustin/magic-mirror-voice) |whyjustin |Voice control based on based on Sphinx and Alexa. |Abandoned. No reactions to Pull Requests and issues since years. Seems not to work anymore. |
|[mmm-udr](https://github.com/crimsonclyde/mmm-udr) |CrimsonClyde |Display own events in default compliments module style. |Deprecated. |
|[mmm-uk-pollen-forecast](https://github.com/szech/mmm-uk-pollen-forecast) |szech |Displays pollen forecast for your area in the UK. |Abandoned. No reactions to issues for a long time. Seems not to work anymore. |
|[voicecontrol](https://github.com/alexyak/voicecontrol) |alexyak |Abandoned. Repo has been archived at 2024-05-16. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[MMM-voice](https://github.com/fewieden/MMM-voice) |fewieden |Offline Voice Recognition Module, with ability to control other modules, based on pocketsphinx. |Abandoned. No reactions to issues since years. Seems not to work anymore. |
|[MMM-VolvoOnCall](https://github.com/eouia/MMM-VolvoOnCall) |eouia |Display Volvo car status and trip information by VolvoOnCall. |Abandoned. Repo has been archived at 2022-03-28. |
|[MMM-VUB-Resto](https://github.com/OscarVsp/MMM-VUB-Resto) |Oscar Vsp |Get the menu of day of the VUB restaurant (Vrije Universiteit Brussel). Based on MMM-json. |Abandoned. Repo has been archived at 2023-09-20. |
|[MMM-weatherforecast](https://github.com/jharttech/MMM-weatherforecast) |jharttech |This is a new version of the weather forecast module. This one does not come as a default module. This version has been edited to allow the days of the week to span left to right, each with its own weather icon and details. Uses openweathermap.org API Key. |Abandoned. The author no longer maintains this module. |
|[MMM-WindyV3](https://github.com/jhogendorn/MMM-WindyV3) |jhogendorn |Adds the windy weather map which covers the whole screen. |Abandoned. Repo has been archived at 2026-03-30. |
|[wuforecast](https://github.com/MattLugar/wuforecast) |MattLugar |Weather Underground Forecast Module retrieves forecast from Weather Underground. Also adds a percentage probability of precipitation to forecast display. |Deprecated. Wunderground API isn't working anymore. |
|[MMM-WunderGround](https://github.com/RedNax67/MMM-WunderGround) |RedNax67 |Display weather based on wunderground API. |Deprecated. Wunderground API isn't working anymore. Check out MMM-MyWeather which is a fork with another API. |
|[MMM-wundergroundBar](https://github.com/Fifteen15Studios/MMM-wundergroundBar) |Fifteen15Studios |Minimalist Weather for the bottom_bar or thirds position of your mirror. |Deprecated. Wunderground API isn't working anymore. |
|[MMM-WWI](https://github.com/mykle1/MMM-WWI) |Mykle1 |Nope! Not World War I. It's **Weather Without Icons**. Up to the minute weather. Full weather information, yet a small footprint. |Deprecated. DarkSky API no longer works since 2023-03-31. |