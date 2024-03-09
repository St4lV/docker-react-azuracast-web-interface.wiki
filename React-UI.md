# React UI

If you are here i'll assume you want to adapt this project to your own usage so here is a description of every container you'll see in.

---
## Project Progression:
 * [x] Display playlist, artist and name of actual playing song.
 * [x] Audio flux quality choice (128kbps (default); 320kbps; 96kbps)
 * [x] Diffusion schedule up to next day, 23h59 UTC+1 Paris.
 * [x] Timer for playing song
 * [x] Icons with link to social medias related with project
 * [x] Custom audio player 
 * [x] Album/song cover integration
 * [x] Mobile page (95% only design tweaks left)
 * [x] Song & last 10 played display when you click on song metadata
 * [ ] EQ Visualiser
 * [ ] Switch language on main page (French, English)
 * [ ] Rate song popularity (upvote or downvote when song is playing)
 
---

## /src/ files

### App.js

Main component, the root of all your components, you'll import your *App.css* here. The component will be directly used in */public/index.html* .

```js
import React from 'react';
import './App.css';
import UserAgent from './userAgentSwitch';

function App() {
  return (
    <div>
      <UserAgent/>
    </div>
  );
}
export default App;
```

---

### userAgentSwitch.js

Detect if user is a mobile user, and change css class to mobile-classname, unless keep classname. Export **IsMobile Variable

```js
import React, { useEffect, useState } from 'react';
import './App.css';
import Header from './Header';
import AudioPlayer from './AudioPlayer';
import Schedule from './Schedule';
import Endpage from './EndPage';

const UserAgent = () => {
  const [isMobile, setIsMobile] = useState(false);

  useEffect(() => {
    const userAgent = navigator.userAgent;
    setIsMobile(userAgent.match(/Mobile/i));
  }, []);

  return (
    <div className={isMobile ? 'body-mobile' : 'body'}>
      <header><Header isMobile={isMobile} /></header>
      <div className={isMobile ? 'bg-centre-mobile' : 'bg-centre'}>
        <Schedule isMobile={isMobile} />
        <Endpage isMobile={isMobile} />
      </div>
      <div className={isMobile ? 'footer-mobile' : 'footer'}><AudioPlayer isMobile={isMobile} /></div>
    </div>
  );
};

export default UserAgent;
```

---

### Schedule.js

Used to display schedule of playlists that will be played by the radio up to next day 23:59 using **Azuracast Instance API**

```js
import React, { useEffect, useState } from 'react';

const Schedule = () => {
  const [scheduleData, setScheduleData] = useState([]);

  useEffect(() => {
    const fetchSchedule = async () => {
      try {
        const response = await fetch('https://radio.tirnatek.fr/api/station/tntr/schedule?now=now&rows=48');
        const gp = await response.json();

        const scheduleRows = gp.map((playlist, index) => {
          const startDate = new Date(playlist.start);
          const formattedTime = isNaN(startDate)
            ? new Date(playlist.start.replace(/[\sT+]/g, ' ')).toLocaleTimeString('en-US', { hour12: false, hour: '2-digit', minute: '2-digit' })
            : startDate.toLocaleTimeString('en-US', { hour12: false, hour: '2-digit', minute: '2-digit' });

          return (
            <tr key={index}>
              <td>{playlist.name}</td>
              <td>{formattedTime}</td>
            </tr>
          );
        });

        setScheduleData(scheduleRows);
      } catch (error) {
        console.error('Error fetching schedule:', error);
      }
    };

    fetchSchedule();
  }, []);

  return (
    <table id="scheduleTable">
      <caption>
        <h1>Planning de diffusion</h1>
        <h3>(Effectif jusqu'au lendemain, minuit.)</h3>
      </caption>
      <thead>
        <tr>
          <th>Playlist</th>
          <th>Heure de diffusion</th>
        </tr>
      </thead>
      <tbody id="scheduleBody" className="policePlaylist">
        {scheduleData}
      </tbody>
    </table>
  );
};

export default Schedule;

```

### Header.js

This component is a bus for every files in [*/src/Header/*](https://github.com/St4lV/docker-react-azuracast-web-interface/wiki/React-UI#srcheader-files), it propagate **Is-Mobile** to next components.

```js
import SocialIcons from "./Header/SocialIcons";
import TimeDisplay from "./Header/TimeDisplay";

function Header({ isMobile }) {
  return (
    <div className={isMobile ? 'header-mobile' : 'header'}>
      <SocialIcons isMobile={isMobile} />
      <div className={isMobile ? 'title-header-mobile' : 'title-header'}>
        <h1>Tirnatek Radio</h1>
     </div>
      <div className={isMobile ? 'time-display-mobile' : 'time-display'}>
        <TimeDisplay isMobile={isMobile} />
     </div>
    </div>
  );
}

export default Header;
```

### AudioPlayer.js

This component is a bus for every files in [*/src/AudioPlayer/*](https://github.com/St4lV/docker-react-azuracast-web-interface/wiki/React-UI#srcaudioplayer-files), it propagate **Is-Mobile** to next components.

```js
import AudioPlayerComp from "./AudioPlayer/AudioPlayerComp";
import VolumeControl2 from "./Header/VolumeControl2";
import MetadataGet from "./AudioPlayer/MetadataGet";
function AudioPlayer( {isMobile} ){
    return (
        <div>
             <div className='lecteurAudio'>
            <AudioPlayerComp isMobile={isMobile}/>
            <div className={isMobile ? 'bresil' : 'volume-control'}>
            <VolumeControl2 isMobile={isMobile}/>
            <div/></div>
            <MetadataGet isMobile={isMobile}/>
            
        </div>
        </div>
    )

}
export default AudioPlayer
```

## /src/Header/ files

## /src/AudioPlayer/ files