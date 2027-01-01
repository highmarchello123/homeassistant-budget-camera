# Budget Wi-Fi camera in Home Assistant, with motion alerts

Many cheap Wi-Fi cameras (often used with apps like iCam365) show a picture in Home Assistant
but never report motion. This guide detects motion from the video itself and sends a photo to
your phone.

> **Status:** first version. The blueprint has not been tested in Home Assistant yet.
> Please report problems as an issue.

**You need:** a camera with **RTSP** (ideally also **ONVIF**) and the Home Assistant app on your phone.
Cloud-only cameras without RTSP will not work.

## 1. Prepare the camera

1. Connect it to your Wi-Fi with the manufacturer's app.
2. **Set a password.** Some cameras ship without one.
3. If the app has a switch for ONVIF or RTSP, turn it on.
4. Give it a **fixed IP address** in your router.
5. If your router can do it, block the camera's internet access. The manufacturer's app will then
   no longer work away from home.

## 2. Add it to Home Assistant

**Settings → Devices & services → Add integration → ONVIF.**
Enter IP address, user and password. Common ports: `80`, `8000`, `8899`.

If ONVIF does not work, use the **Generic Camera** integration with the RTSP address. The path
depends on the model. Common examples:

```
rtsp://USER:PASSWORD@CAMERA-IP:554/0/av1
rtsp://USER:PASSWORD@CAMERA-IP:554/live/ch0
rtsp://USER:PASSWORD@CAMERA-IP:554/11
```

To try an address, open it in VLC under "Open Network Stream".

## 3. Detect motion from the picture

Keep the address with the password in `secrets.yaml`, not in your configuration:

```yaml
# secrets.yaml
camera_rtsp: "rtsp://USER:PASSWORD@CAMERA-IP:554/0/av1"
```

```yaml
# configuration.yaml
binary_sensor:
  - platform: ffmpeg_motion
    name: Camera motion
    input: !secret camera_rtsp
    changes: 10   # higher = less sensitive
    reset: 20     # seconds until the sensor turns off again
```

If you already have a `binary_sensor:` section, add only the entry below it. Check the
configuration and restart Home Assistant. This creates `binary_sensor.camera_motion`.

The detection runs all the time and needs processing power. On a small Raspberry Pi, point it at
the camera's low-resolution substream.

## 4. Alerts on your phone

1. Copy `motion-notification.yaml` to `config/blueprints/automation/budget_camera/`.
2. **Developer tools → YAML → Reload automations.**
3. **Settings → Automations & scenes → Blueprints → "Budget camera" → Create automation.**
4. Pick sensor, camera and phone. Under "Only if" you can set, for example, nobody at home.

## Troubleshooting

| Problem | Try |
|---|---|
| Too many alerts | raise `changes`, make the pause longer |
| No alerts | lower `changes`, check the RTSP address in VLC |
| Alert without picture | check in the app that the camera shows a still image in Home Assistant |
| False alarms at night | insects near the lens: move the camera or turn off the IR light |

## Note

Only film what you are allowed to film: not public ground or your neighbours, and tell your visitors.
