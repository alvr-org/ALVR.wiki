Controller tracking will always be difficult. There are so many factors that influence the latency and the motion prediction. Its not something like "100ms" constantly, but depends on your movements and even the movement of the headset.

There are many parameters that influence the movement that can be changed:

- Tracking is currently async to the rendering and running at 3*72=216Hz
- movement prediction is set to 0 to get the latest tracking info -> no prediction on the quest
- info is send to SteamVR
- tracking info is fed into SteamVR with an offset of 10ms to enable SteamVR pose prediction
- the tracking point on the Quest is different that the point on the Rift S. Angular acceleration and linear acceleration of the controller needed to be transformed to the new reference.

There is a trade off between fast but wobbly and overshooting controllers and controllers that have a certain latency. For me, the current settings are perfectly playable for games like Skyrim, Fallout or Arizona Sunshine. Games like Beat Saber might be an issue. 

You can change the 10ms offset for SteamVR in the "Other" tab of ALVR (Controller Pose Offset). 
The parameter defines how old the data that is fed into SteamVR is and controls the SteamVR pose prediction. Set it to 0 to disable all predictions

The default is 0.01=10ms. Its the amount of time I needed to be able swing my sword in skyrim without feeling weird. Its very possible that this value depends on the person, thats why its on the gui and you can change it on the fly



