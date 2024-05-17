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

![Screenshot 2024-05-17 111105](https://github.com/wolf-package/unity-common/assets/102142404/b93489df-88b9-44a9-9e48-4523a9fe9fe8)


- Note: If you drag more than one `AudioClip` into the list, `SoundData` will return a random `AudioClip` in the list

- Play sound fx and music

```csharp

    public SoundData soundFX;
    public SoundData music;
    private SoundCache _soundCache;

    public void PlaySoundFX()
    {
        _soundCache = AudioManager.Instance.PlaySfx(soundFX);
    }

    public void PauseSoundFX()
    {
        AudioManager.Instance.PauseSfx(_soundCache);
    }

    public void ResumeSoundFX()
    {
        AudioManager.Instance.ResumeSfx(_soundCache);
    }

    public void FinishSoundFX()
    {
        AudioManager.Instance.FinishSfx(_soundCache);
    }

    public void StopSoundFX()
    {
        AudioManager.Instance.StopSfx(_soundCache);
    }

    public void StopAllSoundFX()
    {
        AudioManager.Instance.StopAllSfx();
    }

    public void PlayMusic()
    {
        AudioManager.Instance.PlayMusic(music);
    }

    public void PauseMusic()
    {
        AudioManager.Instance.PauseMusic();
    }

    public void ResumeMusic()
    {
        AudioManager.Instance.ResumeMusic();
    }

    public void StopMusic()
    {
        AudioManager.Instance.StopMusic();
    }

```
