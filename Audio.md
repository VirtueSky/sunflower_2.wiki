### What
Support play audio

Use Pool for spawning `SoundComponents` (with `AudioSource` attached)

### Use
- Create `SoundComponent` Prefab

![Screenshot 2024-05-17 105818](https://github.com/wolf-package/unity-common/assets/102142404/49bd5e7a-6e5c-4df6-9061-7ac3025991c5)

- Attach `AudioManager` to scene to handle play sound FX and Music background (don't destroy)

![Screenshot 2024-05-17 105718](https://github.com/wolf-package/unity-common/assets/102142404/cbd30477-b8a6-4c64-91ea-d5fb6893eb9b)

- Create `SoundData`
`SoundData` contains `AudioClip`, and `loop`, `volume`, `fade music` parameters for customization

Right-click folder > `Create` > `Unity-Common` > `Audio` > `SoundData` or create from Unity-Common Control Panel 

![Screenshot 2024-05-17 110442](https://github.com/wolf-package/unity-common/assets/102142404/50547768-9df5-47dd-98b9-be0e29a377d9)



- Note: If you drag more than one `AudioClip` into the list, `SoundData` will return a random `AudioClip` in the list

