# 2018-03-21
#### There are several things you must do before coding:
1. [Download & Install Myo SDK ](https://developer.thalmic.com/downloads)
2. Add **MyoSDK** package in your UWP Project. (Right click on the **Reference** in the project -> **Manage NuGet Packages** -> Choose **Browse** -> Enter **Myo SDK** in the search field -> Click **Install** )
3. Download [Myo Global Media Keys Control](https://market.myo.com/app/54eb721ee4b07a1270f42ca2/global-media-keys-control), then **Add** to Myo **Application Manager**. (Only Control Media). 
- **Global Media Keys Control Use Details** - https://support.getmyo.com/hc/en-us/articles/205719915-Controlling-media-on-your-computer-with-Myo

*****
#### If you completed the above thing, OK, Let' Go! 💯 

1. First, you must be extended interface **INotifyPropertyChanged**:
```C#
    public sealed partial class SongPlayPage : Page, INotifyPropertyChanged
    {
        private readonly global::Myo.Myo _myo;
           
        public event PropertyChangedEventHandler PropertyChanged;
```
```C#
        public SongPlayPage()
        {
            this.InitializeComponent();

            _myo = new global::Myo.Myo();
            _myo.Connect();

            _myo.OnPoseDetected += _myo_OnPoseDetected;
            _myo.DataAvailable += _myo_DataAvailable;
            _myo.OnError += _myo_OnError;

        }
```
```C#
        private void _myo_OnError(object sender, MyoErrorEventArgs e)
        {
            Debug.WriteLine("Problem connecting to Myo." + Environment.NewLine + e.Message);
        }

        private void _myo_DataAvailable(object sender, MyoDataEventArgs e)
        {
            
        }
        /// <summary>
        /// Myo control  play music, Pose Type is Double Tap
        /// </summary>
        private async void playMusic()
        {
            await Windows.ApplicationModel.Core.CoreApplication.MainView.CoreWindow.Dispatcher.RunAsync(CoreDispatcherPriority.Normal,
                () =>
                {
                    this.MediaPlayer.Play();
                    //this.MediaPlayer.Pause();
                    this.BttnPlay.Visibility = Visibility.Visible;
                    this.BttnStop.Visibility = Visibility.Collapsed;
                });
        }
        /// <summary>
        /// Myo control  stop music, Pose Type is FingersSpread.
        /// </summary>
        private async void stopMusic()
        {
            await Windows.ApplicationModel.Core.CoreApplication.MainView.CoreWindow.Dispatcher.RunAsync(CoreDispatcherPriority.Normal,
                () =>
                {
                    this.MediaPlayer.Stop();
                    this.BttnPlay.Visibility = Visibility.Collapsed;
                    this.BttnStop.Visibility = Visibility.Visible;
                });
        }
        /// <summary>
        /// Myo control play previous music, Pose Type is Wave In
        /// </summary>
        private async void playPrevious()
        {
            await Windows.ApplicationModel.Core.CoreApplication.MainView.CoreWindow.Dispatcher.RunAsync(CoreDispatcherPriority.Normal,
                () =>
                {
                    if (IsSongSelected())
                    {
                        GetPreviousSong();
                        PlaySongInternal();
                    }
                });
        }
        /// <summary>
        /// Myo control play Next music, Pose Type is Wave Out.
        /// </summary>
        private async void playNext()
        {
            await Windows.ApplicationModel.Core.CoreApplication.MainView.CoreWindow.Dispatcher.RunAsync(CoreDispatcherPriority.Normal,
                () =>
                {
                    if (IsSongSelected())
                    {
                        GetNextSong();
                        PlaySongInternal();
                    }
                });
            
        }
        /// <summary>
        /// Myo control pause music, Pose Type is Fist
        /// </summary>
        private async void pauseMusic()
        {
            await Windows.ApplicationModel.Core.CoreApplication.MainView.CoreWindow.Dispatcher.RunAsync(CoreDispatcherPriority.Normal,
                () =>
                {
                    this.MediaPlayer.Pause();
                    this.BttnPlay.Visibility = Visibility.Collapsed;
                    this.BttnStop.Visibility = Visibility.Visible;
                });
        }

        /// <summary>
        /// Myo Pose Detected
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void _myo_OnPoseDetected(object sender, MyoPoseEventArgs e)
        {
            if (e.Pose == MyoPoseEventArgs.PoseType.DoubleTap) // Double Tap = Play Music
            {
                playMusic();
               
            }
            if (e.Pose == MyoPoseEventArgs.PoseType.FingersSpread) // Fingers Spread = Stop Music
            {
                stopMusic();
            }
            if (e.Pose == MyoPoseEventArgs.PoseType.WaveIn) // Wave In (Left) = Previous
            {
                playPrevious();
            }
            if (e.Pose == MyoPoseEventArgs.PoseType.WaveOut) // Wave Out (Right) = Next
            {
                playNext();
            }
            if (e.Pose == MyoPoseEventArgs.PoseType.Fist) // Fist Roll = Volume down & up
            {
                pauseMusic();
            }

            switch (e.Pose)
            {
                case MyoPoseEventArgs.PoseType.Rest:
                    Debug.WriteLine("Rest");
                    break;
                case MyoPoseEventArgs.PoseType.Fist:
                    Debug.WriteLine("Fist");
                    break;
                case MyoPoseEventArgs.PoseType.WaveIn:
                    Debug.WriteLine("WaveIn");
                    break;
                case MyoPoseEventArgs.PoseType.WaveOut:
                    Debug.WriteLine("WaveOut");
                    break;
                case MyoPoseEventArgs.PoseType.DoubleTap:
                    Debug.WriteLine("DoubleTap");
                    break;
                case MyoPoseEventArgs.PoseType.FingersSpread:
                    Debug.WriteLine("FingersSpread");
                    break;
                default:
                    break;
            }
        }

```


## References:
- Myo UWP Tutorial - https://elbruno.com/2016/08/02/myo-windows-10-uwp-apps-myo-and-visual-studio-2015/
- Myo Download - https://developer.thalmic.com/downloads
- Get the CoreDispatcher(UI) - https://stackoverflow.com/questions/16477190/correct-way-to-get-the-coredispatcher-in-a-windows-store-app