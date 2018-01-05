
# First example

Get this approach from the script [02_cozmo_face_mirror.py](https://github.com/anki/cozmo-python-sdk/blob/master/examples/tutorials/02_cozmo_face/02_cozmo_face_mirror.py) from the SDK examples

```python
    robot.camera.image_stream_enabled = True
    robot.camera.color_image_enabled  = True   # optional

    while True:
        duration_s = 0.1  # time to display each camera frame on Cozmo's face

        latest_image = robot.world.latest_image

        if latest_image is not None:
            # Do what we have to do with the image

        time.sleep(duration_s)
```
Issues with this code:
* Most of the time, during the first loops, I never get any image,
* When I enabled the color, the first image was in grayscale, and then the other images are with colors

# Second example

This example comes from the forum thread "[Getting raw image from Cozmo](https://forums.anki.com/t/getting-raw-image-from-cozmo/2779)

We use the same approach than in the example 1, but ensure that we have an image ready to be captured

```python
def run(sdk_conn):
    '''The run method runs once Cozmo is connected.'''
    robot = sdk_conn.wait_for_robot()
    robot.camera.image_stream_enabled = True
    image = None
    while image is None:
        image = robot.world.latest_image
        print("image = %s" % image)
        time.sleep(0.1)
```

# Third example

Same source: "[Getting raw image from Cozmo](https://forums.anki.com/t/getting-raw-image-from-cozmo/2779)

This approach uses events in order to be sure that we capture the image when an image is ready.

```python
def on_raw_cam_image(event, *, image, **kw):
    print("Received raw cam image", event, image)

def on_cam_image(event, *, image, **kw):
    print("Received cam image", event, image)

def run(sdk_conn):
    '''The run method runs once Cozmo is connected.'''
    robot = sdk_conn.wait_for_robot()
    robot.camera.image_stream_enabled = True

    # Example 1: Wait for a EvtNewRawCameraImage event (Raw Camera Image)
    try:
        event = robot.world.wait_for(cozmo.camera.EvtNewRawCameraImage, timeout=1)
        print("event = %s" % event)
    except asyncio.TimeoutError:
        print("Timed out waiting for EvtNewRawCameraImage")

    # Example 2: Wait for a EvtNewCameraImage event
    #   unlike above this provides a cozmo.world.CameraImage which contains a raw image
    #   AND allows you to apply debug annotations to it too:
    try:
        event = robot.world.wait_for(cozmo.world.EvtNewCameraImage, timeout=1)
        print("event = %s" % event)
    except asyncio.TimeoutError:
        print("Timed out waiting for EvtNewCameraImage")

    # Example 3: Add handler(s):
    handler1 = robot.world.add_event_handler(cozmo.camera.EvtNewRawCameraImage, on_raw_cam_image)
    handler2 = robot.world.add_event_handler(cozmo.world.EvtNewCameraImage, on_cam_image)

    #Sleep for a while - you should see multiple prints from the events whilst we sleep
    time.sleep(1)
```
