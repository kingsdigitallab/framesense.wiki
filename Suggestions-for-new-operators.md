Here's are some ideas of new operators that would be useful to add to FrameSense:

1. Overlay timestamps on a video or clip. The purpose is to help Video or Vision Language models more accurately locate frames or sections of interest while prompting them with a video. This could be achieved with `ffmpeg`.

2. Detect and extract cinematographic properties of the shots using a specialised model like [ShotVL](https://huggingface.co/Vchitect/ShotVL-7B).

3. Implement an alternative method for shot detection as we know PySceneDetect can be poor for some types of videos or require manual tuning for particular videos. This would complement the existing operator `make_shots_scenedetect`.

4. Develop an alternative to `answer_videos_vlm` that uses a remote Openai API instead of local transformers-based inference to answer any question about a video

5. Overlay a transcription onto the video. This can be useful to help video understanding models which can't take audio as input (e.g. Qwen), to read the subtitles from the image and greatly improve their understanding of the meaning of the unfolding events.

You can find [a skeleton of an operator under the workshop folder](https://github.com/kingsdigitallab/framesense/tree/develop/workshop/operators/timecode_clip_ffmpeg)