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

Detect if user is a mobile user, and change css class to mobile-classname, unless keep classname. Export **IsMobile** Variable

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

---

### AudioButtons.js

This component change the bitrate of received flux by using mountpoints from Azuracast. Make sure to replace radio.tirnatek.fr to your actual **Azuracast Instance** domain.

```js
import React, { useState } from 'react';
import Icon96kbps from './networkIcons/Icon96kbps';
import Icon128kbps from './networkIcons/Icon128kbps';
import Icon320kbps from './networkIcons/Icon320kbps';

function AudioButtons({ isMobile }) {
  const [showBitrateButtons, setShowBitrateButtons] = useState(false);
  const [currentBitrate, setCurrentBitrate] = useState(<Icon128kbps />);

  function toggleBitrateButtons() {
    setShowBitrateButtons(!showBitrateButtons);
  }

  function handleButtonClick(event) {
    const source = event.target.getAttribute('data-source');
    const audioElement = document.getElementById('lecteurAudio');
    audioElement.setAttribute('src', source);
    audioElement.load();
    audioElement.play();
    setShowBitrateButtons(false);

    // Dynamically set the current bitrate based on the clicked button
    const iconComponent =
      event.target.className === (isMobile ? 'mc1' : 'c1') ? (
        <Icon96kbps />
      ) : event.target.className === (isMobile ? 'mc2' : 'c2') ? (
        <Icon128kbps />
      ) : (
        <Icon320kbps />
      );

    setCurrentBitrate(iconComponent);
  }

  return (
    <div className={isMobile ? 'audioButton-mobile' : 'audioButton'}>
      <p>Adapter le débit selon votre connexion</p>
      <button className={isMobile ? 'default-bitrate-mobile' : 'default-bitrate'} onClick={toggleBitrateButtons}>
        {currentBitrate}
      </button>
      {showBitrateButtons && (
        <div className={isMobile ? 'bitrateOptions-mobile' : 'bitrateOptions'}>
          <button className={isMobile ? 'mc1' : 'c1'} data-source="https://radio.tirnatek.fr/listen/tntr/tntr96.mp3" onClick={handleButtonClick}>
            <Icon96kbps />
          </button>
          <button className={isMobile ? 'mc2' : 'c2'} data-source="https://radio.tirnatek.fr/listen/tntr/tntr128.mp3" onClick={handleButtonClick}>
            <Icon128kbps />
          </button>
          <button className={isMobile ? 'mc3' : 'c3'} data-source="https://radio.tirnatek.fr/listen/tntr/tntr320.mp3" onClick={handleButtonClick}>
            <Icon320kbps />
          </button>
        </div>
      )}
    </div>
  );
}

export default AudioButtons;

```

---

### SocialIcons.js

This script add social networks icons to link to related accounts around this project. Hide an Volume control to PC users but not to Mobile users.

```js
import { useState } from 'react';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { faInstagram, faDiscord, faGithub } from '@fortawesome/free-brands-svg-icons';
import { faBars } from '@fortawesome/free-solid-svg-icons';
import VolumeControl from "./VolumeControl";
import AudioButtons from './AudioButtons';

function SocialIcons({ isMobile }) {
  const [isDropdownOpen, setIsDropdownOpen] = useState(false);

  const toggleDropdown = () => {
    setIsDropdownOpen(prevState => !prevState);
  };

  return (
    <div>
      <div className={isMobile ? 'apb-barres-mobile' : 'apb-barres'}>
        <div onClick={toggleDropdown}>
          <FontAwesomeIcon icon={faBars} />
        </div>
      </div>
      {isDropdownOpen && (
        <div className={isMobile ? 'social-icons-mobile' : 'social-icons'}>
          <div className="dropdown-content">
            <div className="icons-container">
              <a href="https://instagram.com/tirnatek" className="lieninsta" target="_blank" rel="noreferrer">
                <div className="apb-insta">
                  <FontAwesomeIcon icon={faInstagram} />
                </div>
              </a>
              <a href="https://discord.gg/mCY6mPP7Gw" className="liendiscord" target="_blank" rel="noreferrer">
                <div className="apb-discord">
                  <FontAwesomeIcon icon={faDiscord} />
                </div>
              </a>
              <a href="https://github.com/St4lV/docker-react-azuracast-web-interface" className="liengithub" target="_blank" rel="noreferrer">
              <div className="apb-github">
                  <FontAwesomeIcon icon={faGithub} />
                </div>
              </a>
            </div>
         </div>
         <div className={isMobile ? 'volume-control-mobile' : 'bresil'}>
         <VolumeControl isMobile={isMobile}/>
        </div>
          <AudioButtons isMobile={isMobile}/>
        </div>
      )}
    </div>
  );
}

export default SocialIcons;

```

---

### TimeDisplay.js

Get actual time, convert it to UTC+1 since the service in hosted in France for a french targeted public and display actual time.

```js
import React, { useState, useEffect } from 'react';

function TimeDisplay() {
  const [heureParis, setHeureParis] = useState('');

  useEffect(() => {
    const intervalID = setInterval(() => {
      updateHeureParis();
    }, 1000);

    // Nettoyer l'intervalle lorsque le composant est démonté
    return () => clearInterval(intervalID);
  }, []);

  function updateHeureParis() {
    const date = new Date();
    const options = { timeZone: 'Europe/Paris', hour12: false, hour: '2-digit', minute: '2-digit', second: '2-digit' };
    const formattedHeureParis = date.toLocaleString('en-US', options);
    setHeureParis(formattedHeureParis);
  }

  return (
    <div>
      <p><span id="heureParis">Heure actuelle: {heureParis}</span></p>
    </div>
  );
}

export default TimeDisplay;
```

---

### VolumeControl(2).js

The two versions are the same volume control module, one is for Mobile the other one for PCs users, when one is displayed other is masked.
This component control the volume from the received flux by possibility to bring from 0 to 100 and mute the volume on the website. 

```js
import React, { useState, useEffect } from 'react';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { faVolumeHigh, faVolumeLow, faVolumeXmark } from '@fortawesome/free-solid-svg-icons';

function VolumeControl({ isMobile }) {
  const [savedVolume, setSavedVolume] = useState(1);
  const [currentVolume, setCurrentVolume] = useState(1);
  const [isMuted, setIsMuted] = useState(false);

  useEffect(() => {
    const storedVolume = localStorage.getItem('savedVolume');
    if (storedVolume !== null) {
      setSavedVolume(parseFloat(storedVolume));
      setCurrentVolume(parseFloat(storedVolume));
      if (parseFloat(storedVolume) === 0) {
        setIsMuted(true);
      }
    }
  }, []);

  const handleVolumeChange = (e) => {
    const newVolume = parseFloat(e.target.value);
    setCurrentVolume(newVolume);
    updateVolume(newVolume);
    setIsMuted(newVolume === 0);
  };

  const toggleMute = () => {
    setIsMuted(!isMuted);
    if (isMuted) {
      setCurrentVolume(savedVolume);
      updateVolume(savedVolume);
    } else {
      setSavedVolume(currentVolume);
      setCurrentVolume(0);
      updateVolume(0);
    }
  };

  const updateVolume = (volume) => {
    const lecteurAudio = document.getElementById('lecteurAudio');
    lecteurAudio.volume = volume;
    localStorage.setItem('savedVolume', volume);
  };

  const getVolumeIcon = () => {
    if (isMuted || currentVolume === 0) {
      return faVolumeXmark;
    } else if (currentVolume > 0.5) {
      return faVolumeHigh;
    } else {
      return faVolumeLow;
    }
  };

  return (
    <div className={isMobile ? 'volume-control-mobile' : 'volume-control'}>
      <button id={isMobile ? 'muteVol-mobile' : 'muteVol'} onClick={toggleMute}>
        <FontAwesomeIcon icon={getVolumeIcon()} />
      </button>
    <div className='slideVol'>
      <label htmlFor="volume"></label>
      <input
        type="range"
        id="volume"
        min="0"
        max="1"
        step="0.1"
        value={currentVolume}
        onChange={handleVolumeChange}
      />
    </div>
    </div>
  );
}

export default VolumeControl;

---

## /src/Header/networkIcons/ files

The 3 custom icons import for the quality choice audio flux buttons, the

### Icon96kbps.js
```js
import React from 'react';
import icon96kbps from './iconedebit1.png';

    const Icon96kbps = ({ altText, size = 2,width, height, }) => {
      const styles = {
        width: `${size}em`,
        height: `${size}em`,
      };
      return (
        <img src={icon96kbps} alt={altText} style={styles} width={width} height={height} />
      );
    };
export default Icon96kbps;
```
### Icon128kbps.js
```js
import React from 'react';
import icon128kbps from './iconedebit2.png';
    const Icon128kbps = ({ altText, size = 2,width, height, }) => {
      const styles = {
        width: `${size}em`,
        height: `${size}em`,
      };
      return (
        <img src={icon128kbps} alt={altText} style={styles} width={width} height={height} />
      );
    };
export default Icon128kbps;
```

### Icon320kbps.js
```js
import React from 'react';
import icon320kbps from './iconedebit3.png'; 

    const Icon320kbps = ({ altText, size = 2,width, height, }) => {
      const styles = {
        width: `${size}em`,
        height: `${size}em`,
      };
      return (
        <img src={icon320kbps} alt={altText} style={styles} width={width} height={height} />
      );
    };
export default Icon320kbps;
```

## /src/AudioPlayer/ files

### AudioPlayerComp.js

Play, Pause buttons and sw

```js
import React, { useState } from 'react';
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
import { faPlay, faStop } from '@fortawesome/free-solid-svg-icons';

function AudioPlayerComp({ isMobile }) {
  const audioSource = 'https://radio.tirnatek.fr/listen/tntr/tntr128.mp3';
  const [isPlaying, setIsPlaying] = useState(false);
  function handlePlayPauseClick() {
    const lecteurAudio = document.getElementById('lecteurAudio');

    if (lecteurAudio.paused) {
      lecteurAudio.play();
      setIsPlaying(true);
    } else {
      lecteurAudio.pause();
      setIsPlaying(false);
    }
  }
  return (
    <div>
      <button id={isMobile ? 'playButtonMobile' : 'playButton'} onClick={handlePlayPauseClick}>
        <div className="play-button">
          <FontAwesomeIcon id="icon-play" icon={isPlaying ? faStop : faPlay} />
        </div>
      </button>
      <audio id="lecteurAudio" controls>
        <source src={audioSource} type="audio/mp3" style={{ display: 'none' }} />
        Votre navigateur ne supporte pas l'élément audio.
      </audio>
    </div>
  );
}

export default AudioPlayerComp;
```

### DisplaySongInfo.js

display metadatas and cover from last 10 songs using **Azuracast Instance API**, make sure to adapt the domain.

```js
import React, { useState, useEffect } from 'react';

const RadioPlayer = ({ isMobile }) => {
  const [radioData, setRadioData] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        const response = await fetch('https://radio.tirnatek.fr/api/nowplaying_static/tntr.json');
        const data = await response.json();
        setRadioData(data);
      } catch (error) {
        console.error('Error fetching radio data:', error);
      }
    }
    fetchData();
    const interval = setInterval(() => {
        fetchData(); // Appel toutes les 20 secondes
      }, 20000);
  
      return () => clearInterval(interval); // Nettoyage de l'intervalle
    }, []);

  return (
    <div className={isMobile ? 'history-song-mobile' : 'history-song'} style={{ maxHeight: '500px', overflowY: 'scroll' }}>
      {radioData && (
        <div>
          <h2>Now Playing:</h2>
          <div className='np-display'>
          {radioData.now_playing?.song?.art && <img className={isMobile ? 'img-history-mobile' : 'img-history'} src={radioData.now_playing.song.art} alt="Now Playing Art" />}
          <div className='song-details'>
          <p className='song-title'>{radioData.now_playing?.song?.title}</p>
          <p className='song-artist'>{radioData.now_playing?.song?.artist}</p>
         </div>
         </div>
          <br/>
          
          <h2>Song History:</h2>
          {radioData.song_history.map((song, index) => (
            <div key={index} className='song-history-entry'>
              {song.song?.art && <img className={isMobile ? 'img-history-mobile' : 'img-history'} src={song.song.art} alt="Song Art" />}
              <div className='song-details'>
                <p className='song-title'>{song.song?.title}</p>
                <p className='song-artist'>{song.song?.artist}</p>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
  
};

export default RadioPlayer;
```

###MetadataGet.js

display metadatas and cover from actual 10 song using **Azuracast Instance API**, make sure to adapt the domain.


```js
import React, { useState, useEffect, useCallback, useRef } from 'react';
import DisplaySongInfo from './DisplaySongInfo'; 

const MetadataGet = ({ isMobile }) => {
  const [metadata, setMetadata] = useState({
    artist: '',
    title: '',
    elapsedValue: 0,
    elapsedUpdate: 0,
    duration: 1,
    songId: '',
    songImg: '',
    isLive: false,
    playlist: '',
    streamerName: ''
  });
  const [showInfo, setShowInfo] = useState(false);
  const [hasPlaylist, setHasPlaylist] = useState(false);

  const updateMusicInfo = useCallback((artist, title, elapsedValue, duration, songId, songImg) => {
    setMetadata(prevMetadata => ({
      ...prevMetadata,
      artist,
      title,
      elapsedValue,
      elapsedUpdate: elapsedValue,
      duration,
      songId,
      songImg
    }));
  }, []);

  const fetchData = useCallback(() => {
    fetch('https://radio.tirnatek.fr/api/nowplaying_static/tntr.json')
      .then(response => {
        if (!response.ok) {
          throw new Error('Failed to fetch data');
        }
        return response.json();
      })
      .then(np => {
        const artist = np.now_playing.song.artist;
        const title = np.now_playing.song.title;
        const elapsed = parseInt(np.now_playing.elapsed) || 0;
        const duration = parseInt(np.now_playing.duration) || 0;
        const songId = np.now_playing.sh_id;
        const songImg = np.now_playing.song.art;
        const isLive = np.live.is_live;
        const playlist = np.now_playing.playlist;
        const streamerName = np.live.streamer_name;

        updateMusicInfo(artist, title, elapsed, duration, songId, songImg);

        if (!isLive) {
          const badge = playlist !== "" ? `Playlist: ${playlist}` : 'LIVE AUDIO';
          setMetadata(prevMetadata => ({ ...prevMetadata, isLive, playlist: badge }));
        } else {
          const badge = `Live: ${streamerName}`;
          setMetadata(prevMetadata => ({ ...prevMetadata, isLive, playlist: badge }));
        }

        setTimeout(fetchData, 15000);
      })
      .catch(error => {
        console.error(`Failed to fetch data. Retrying in 30 seconds... Error: ${error.message}`);
        setTimeout(fetchData, 30000);
      });
  }, [updateMusicInfo]);

  useEffect(() => {
    const fetchDataWrapper = () => {
      fetchData();
    };
    fetchDataWrapper();
  }, [fetchData]); 

  useEffect(() => {
    setHasPlaylist(metadata.playlist !== '');
  }, [metadata.playlist]);

  useEffect(() => {
    const interval = setInterval(() => {
      setMetadata(prevMetadata => ({
        ...prevMetadata,
        elapsedUpdate: prevMetadata.elapsedUpdate + 1
      }));
    }, 1000);

    return () => clearInterval(interval);
  }, []);

  const progress = (metadata.elapsedUpdate / metadata.duration) * 100;
  const metadataBlockRef = useRef(null);

  useEffect(() => {
    const handleClickOutside = (event) => {
      if (metadataBlockRef.current && !metadataBlockRef.current.contains(event.target)) {
        setShowInfo(false);
      }
    };

    document.addEventListener('mousedown', handleClickOutside);

    return () => {
      document.removeEventListener('mousedown', handleClickOutside);
    };
  }, []);

  const handleClickMetadataBlock = () => {
    setShowInfo(!showInfo);
  };

  return (
    <div ref={metadataBlockRef} className='metadata-block' onClick={handleClickMetadataBlock}>
      {hasPlaylist && <div className={isMobile ? 'playlist-mobile' : 'playlist'}>{metadata.playlist}</div>}
      <div className={isMobile ? 'metadata-mobile' : 'metadata'}>
        <h3>{metadata.title}</h3>
        <h3>{metadata.artist}</h3>
        <p>{formatTime(metadata.elapsedUpdate)} / {formatTime(metadata.duration)}</p>
      </div>
      <div className={isMobile ? 'custom-progress-mobile' : 'custom-progress'}>
        <div id="progress-bar" style={{ width: `${progress}%` }}></div>
      </div>
      <div>
        <img src={metadata.songImg} id={isMobile ? 'cover-np-song-mobile' : 'cover-np-song'} alt="Cover" />
      </div>
      {showInfo && (
        <DisplaySongInfo
          onClose={() => setShowInfo(false)}
          songInfo={metadata}
          isMobile={isMobile}
        />
      )}
    </div>
  );
  
};

const formatTime = (timeInSeconds) => {
  const minutes = Math.floor(timeInSeconds / 60);
  const seconds = timeInSeconds - minutes * 60;
  return `${minutes}:${seconds < 10 ? '0' : ''}${seconds}`;
};

export default MetadataGet;
```