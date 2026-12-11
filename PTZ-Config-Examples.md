## Sonoff

[Integration](https://github.com/AlexxIT/SonoffLAN)
```yaml
type: 'custom:webrtc-camera'
entity: ...
ptz:  # optional PTZ controls
  opacity: 0.4  # optional default contols opacity
  service: sonoff.send_command  # service for control PTZ (check Hass docs to your camera)
  data_left:  # service data for each direction
    device: '048123'
    cmd: left
  data_right:
    device: '048123'
    cmd: right
  data_up:
    device: '048123'
    cmd: up
  data_down:
    device: '048123'
    cmd: down
```
## ONVIF

[Integration](https://www.home-assistant.io/integrations/onvif/)

```yaml
type: custom:webrtc-camera
entity: camera.my_camera
ptz:
  service: onvif.ptz
  data_left:
    entity_id: camera.my_camera
    pan: LEFT
    speed: 1
  data_right:
    entity_id: camera.my_camera
    pan: RIGHT
    speed: 1
  data_up:
    entity_id: camera.my_camera
    tilt: UP
    speed: 1
  data_down:
    entity_id: camera.my_camera
    tilt: DOWN
    speed: 1
  data_zoom_in:
    entity_id: camera.my_camera
    zoom: ZOOM_IN
    speed: 1
  data_zoom_out:
    entity_id: camera.my_camera
    zoom: ZOOM_OUT
    speed: 1
  data_home:
    entity_id: camera.my_camera
    move_mode: GotoPreset
    preset: "1"
```

The `speed` parameter can be adjusted between 0 and 1. Zoom and preset controls are optional and depend on camera capabilities. Replace `"1"` with your camera's preset token.

## Xiaomi Dafang (with hack)

[hack](https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks)

```yaml
type: 'custom:webrtc-camera'
entity: ...
ptz:
  service: mqtt.publish
  data_left:
    topic: myhome/dafang/motors/horizontal/set
    payload: left
  data_right:
    topic: myhome/dafang/motors/horizontal/set
    payload: right
  data_up:
    topic: myhome/dafang/motors/vertical/set
    payload: up
  data_down:
    topic: myhome/dafang/motors/vertical/set
    payload: down
```
## Reolink E1 Zoom
```
type: custom:webrtc-camera
entity: camera.reolink_e1_zoom_profile000_mainstream
webrtc: false
ptz:
  service: onvif.ptz
  data_left:
    entity_id: camera.reolink_e1_zoom_profile000_mainstream
    pan: LEFT
    move_mode: ContinuousMove
  data_right:
    entity_id: camera.reolink_e1_zoom_profile000_mainstream
    pan: RIGHT
    move_mode: ContinuousMove
  data_up:
    entity_id: camera.reolink_e1_zoom_profile000_mainstream
    tilt: UP
    move_mode: ContinuousMove
  data_down:
    entity_id: camera.reolink_e1_zoom_profile000_mainstream
    tilt: DOWN
    move_mode: ContinuousMove
  data_zoom_in:
    entity_id: camera.reolink_e1_zoom_profile000_mainstream
    zoom: ZOOM_IN
    move_mode: ContinuousMove
  data_zoom_out:
    entity_id: camera.reolink_e1_zoom_profile000_mainstream
    zoom: ZOOM_OUT
    move_mode: ContinuousMove
```
## Roborock

[Integration](https://github.com/humbertogontijo/homeassistant-roborock)
```yaml
ptz:
  service: roborock.vacuum_remote_control_move
  data_left:
    duration: 0
    rotation: 30
    velocity: 0
    entity_id: vacuum.tank
  data_right:
    duration: 0
    rotation: -30
    velocity: 0
    entity_id: vacuum.tank
  data_up:
    duration: 1000
    rotation: 0
    velocity: 0.29
    entity_id: vacuum.tank
  data_down:
    duration: 1000
    rotation: 0
    velocity: -0.29
    entity_id: vacuum.tank
```
## Tapo

[Integration](https://github.com/JurajNyiri/HomeAssistant-Tapo-Control)

```yaml
type: custom:webrtc-camera
streams:
  - entity: camera.cameraname_hd_stream
    mode: webrtc
muted: true
ptz:
  service: button.press
  data_left:
    entity_id: button.cameraname_move_left
  data_right:
    entity_id: button.cameraname_move_right
  data_up:
    entity_id: button.cameraname_move_up
  data_down:
    entity_id: button.cameraname_move_down
```
## ICSee/DVR-IP/NetSurveillance/Sofia

Check [this issue](https://github.com/AlexxIT/WebRTC/issues/495)

## Eufy

Check [this issue](https://github.com/AlexxIT/WebRTC/issues/217)

## Ezviz PTZ

Check [this issue](https://github.com/AlexxIT/WebRTC/issues/329)

## Imou

Check [this issue](https://github.com/AlexxIT/WebRTC/issues/359)
## Custom

**configuration.yaml**

```yaml
script:
  camera_ptz:
    sequence:
      - service: rest_command.camera_ptz_start
        data:
          param: "{{ direction }}"
      - service: rest_command.camera_ptz_stop
        data:
          param: "{{ direction }}"
```

**card**
```yaml
type: 'custom:webrtc-camera'
entity: ...
ptz:
  service: script.camera_ptz
  data_left:
    direction: directionleft
  data_right:
    direction: directionright
  data_up:
    direction: directionup
  data_down:
    direction: directiondown
```

## Aqara G3

[Integration via Node-RED](https://github.com/sdavides/AqaraPOST-Homeassistant)

```yaml
type: custom:webrtc-camera
url: aqara_g3
ptz:
  service: button.press
  data_left:
    entity_id: button.camera_g3_ptz_left
  data_right:
    entity_id: button.camera_g3_ptz_right
  data_up:
    entity_id: button.camera_g3_ptz_up
  data_down:
    entity_id: button.camera_g3_ptz_down
```

Adjust the stream name and button entity IDs to match your configuration.