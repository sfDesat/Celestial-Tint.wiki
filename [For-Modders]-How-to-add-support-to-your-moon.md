This will be a brief tutorial on how to add support for your modded moon.  
  
Celestial Tint uses LevelTags that are inside the ExtendedLevel. It will read the first tag inside LevelTags and set the appropriate preset. To add support simply open the ExtendedLevel and add the wanted tag at the start.
> [!Warning]
> If no LevelTags are found or compatible, Celestial Tint will fallback to using the PlanetPrefab slot and will use `Wasteland`, `Forest` or `Snow`.
### Supported Tags
- Wasteland
- Forest
- Snow
- Desert
- Ocean
- Company
> [!Note]
> More tags will be added with time and the visuals are subject to change.
### Preview images
![Screenshot_1](https://raw.githubusercontent.com/sfDesat/Celestial-Tint/main/Screenshots/Wasteland.png "Wasteland")
tag: *Wasteland*  
  
![Screenshot_1](https://raw.githubusercontent.com/sfDesat/Celestial-Tint/main/Screenshots/Forest.png "Forest")
tag: *Forest*  
  
![Screenshot_1](https://raw.githubusercontent.com/sfDesat/Celestial-Tint/main/Screenshots/Snow.png "Snow")
tag: *Snow*  
  
![Screenshot_1](https://raw.githubusercontent.com/sfDesat/Celestial-Tint/main/Screenshots/Desert.png "Desert")
tag: *Desert*  
  
![Screenshot_1](https://raw.githubusercontent.com/sfDesat/Celestial-Tint/main/Screenshots/Ocean.png "Ocean")
tag: *Ocean*  
  
![Screenshot_1](https://raw.githubusercontent.com/sfDesat/Celestial-Tint/main/Screenshots/Company.png "Company")
tag: *Company*  
  