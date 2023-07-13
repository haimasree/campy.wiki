multiprocessing.pool.RemoteTraceback: 
"""
Traceback (most recent call last):
  File "C:\Users\owner\miniconda3\envs\envog\lib\site-packages\imageio_ffmpeg\_io.py", line 630, in write_frames
    p.stdin.write(bb)
OSError: [Errno 22] Invalid argument

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\Users\owner\miniconda3\envs\envog\lib\multiprocessing\pool.py", line 121, in worker
    result = (True, func(*args, **kwds))
  File "C:\Users\owner\miniconda3\envs\envog\lib\multiprocessing\pool.py", line 44, in mapstar
    return list(map(*args))
  File "c:\users\owner\src\code\haimasree\campy\campy\campy.py", line 71, in AcquireOneCamera
    writer.WriteFrames(cam_params, writeQueue, stopReadQueue, stopWriteQueue)
  File "c:\users\owner\src\code\haimasree\campy\campy\writer.py", line 153, in WriteFrames
    writer.send(writeQueue.popleft())
  File "C:\Users\owner\miniconda3\envs\envog\lib\site-packages\imageio_ffmpeg\_io.py", line 637, in write_frames
    raise IOError(msg)
OSError: [Errno 22] Invalid argument

FFMPEG COMMAND:
C:\Users\owner\miniconda3\envs\envog\Library\bin\ffmpeg.exe -y -f rawvideo -vcodec rawvideo -s 1920x1200 -pix_fmt gray -r 150.00 -an -i - -an -vcodec libx265 -pix_fmt yuv420p -v warning -r:v 150 -preset fast -tune fastdecode -crf 21 -bufsize 20M -maxrate 10M -bf:v 4 -vsync 0 ./videos\Camera2\test5_cpu.mp4

FFMPEG STDERR OUTPUT:

"""

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "C:\Users\owner\miniconda3\envs\envog\Scripts\campy-acquire-script.py", line 33, in <module>
    sys.exit(load_entry_point('campy', 'console_scripts', 'campy-acquire')())
  File "c:\users\owner\src\code\haimasree\campy\campy\campy.py", line 78, in Main
    p.map_async(AcquireOneCamera,range(params["numCams"])).get()
  File "C:\Users\owner\miniconda3\envs\envog\lib\multiprocessing\pool.py", line 657, in get
    raise self._value
OSError: [Errno 22] Invalid argument

FFMPEG COMMAND:
C:\Users\owner\miniconda3\envs\envog\Library\bin\ffmpeg.exe -y -f rawvideo -vcodec rawvideo -s 1920x1200 -pix_fmt gray -r 150.00 -an -i - -an -vcodec libx265 -pix_fmt yuv420p -v warning -r:v 150 -preset fast -tune fastdecode -crf 21 -bufsize 20M -maxrate 10M -bf:v 4 -vsync 0 ./videos\Camera2\test5_cpu.mp4

FFMPEG STDERR OUTPUT: