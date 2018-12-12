## The Set Of Scripts That Matter

The scripts that make up the player are a large aspect of the 3D Atlanta. As a playable character in a 3D environment, the movement and look scripts are self-explanatory.

![](https://i.imgur.com/OzT6FPA.png)

*(From the Look script)*

```
float deltaX = 0, deltaY = 0;
			if (!GameManager.oculusControllerMode) {
				deltaX = Input.GetAxisRaw ("Mouse X") + Input.GetAxisRaw ("Look X");
				deltaY = Input.GetAxisRaw ("Mouse Y") + Input.GetAxisRaw ("Look Y");
			} else {
				deltaX = OVRInput.Get(OVRInput.RawAxis2D.RThumbstick).x;
			}
```

This essentially is the beginning of the VR implementation for this project. VR was originally implemented using Unity's in-house VR support. If the player is not using a VR controller, it allows for mouse control but otherwise, it would go to the Oculus Rift controller.


The next major script would be the ChronolensController. The chronolens is a feature in 3D Atlanta where the player can essentially view a pre-rendered cubemap as designated locations using a futuristic glass.

![](https://i.imgur.com/vReOisE.png)
![](https://i.imgur.com/18qJG2M.png)

*(From the ChronolensController script)*

```
public void AreaEnter(ChronolensArea area) {
		deactivateAudio.Stop (); //Stop the closing audio if not already.
		chronolenseMaterial.SetTexture ("_CubeMap", area.hdri);
		chronolenseMaterial.SetFloat ("_YawOffset", area.yawOffset);
		VibrateHand (initiateHapticsClip);

		currentState = "Initiate";
		currentStateLayer = 0;
		nextState = "Alpha 1";
		nextStateLayer = 1;
		PlayCurrentState ();
		Audios.PlayAudio (initiateAudio);
	}
```

The interesting aspect with the chronolens is that the actual controller contains little to none of the functionality for looking at the cubemaps. This script contains a lot of the aesthetic instead. This would be the sound and the state machine that play the animations. Where the functionalities lie is actually in the trigger boxes for the cubemaps.


The final two scripts on the player include the OVR Controller Check and the OVR Manager. The OVR Manager is a native Unity script used to integrate the Oculus VR headset and the OVR Controller Check was created by us. The OVR Controller Check script does exactly what it sounds like; it checks the system if there is a VR headset in use. This script then would effect how the Chronolens works and if your hands are visible or not. If you're on the keyboard, they would not be visible.

```
 if (numberOfFramesTested > 0) {
            if (OVRInput.IsControllerConnected(OVRInput.Controller.LTouch) &&
                    OVRInput.IsControllerConnected(OVRInput.Controller.RTouch) && !set) {
				GameManager.oculusControllerMode = true;
				chronolensAnimator.enabled = false;
				chronolensController.InitializeHapticsClips ();
                set = true;
                numberOfFramesTested = 0;
            } else {
                numberOfFramesTested--;
            }
		} else {
			if (!GameManager.oculusControllerMode) {
				GameObject.Destroy (leftHand);
				GameObject.Destroy (rightHand);
			}
		}

```

## Inputs
- WASD to move on keyboard
- Esc to pause
- Right-click in Chronolens area to activate
- These are all hard-coded in