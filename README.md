name: Auto Video Generator

on:
  workflow_dispatch:
    inputs:
      run_number:
        description: 'Run Number'
        default: '1'

jobs:
  create-video:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout repository
      uses: actions/checkout@v3
      
    - name: Install FFmpeg
      run: |
        sudo apt update
        sudo apt install -y ffmpeg
        
    - name: Download images
      run: |
        mkdir -p temp
        wget "https://cdn.pixabay.com/photo/2022/10/28/07/44/contrast-7547668_640.jpg" -O temp/img1.jpg
        wget "https://cdn.pixabay.com/photo/2015/05/31/10/58/smart-790863_640.jpg" -O temp/img2.jpg
        wget "https://cdn.pixabay.com/photo/2017/05/13/12/40/fashion-2309519_640.jpg" -O temp/img3.jpg
        
    - name: Create video scenes
      run: |
        cd temp
        ffmpeg -loop 1 -i img1.jpg -t 3 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" -r 30 -pix_fmt yuv420p scene1.mp4
        ffmpeg -loop 1 -i img2.jpg -t 3 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" -r 30 -pix_fmt yuv420p scene2.mp4
        ffmpeg -loop 1 -i img3.jpg -t 3 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" -r 30 -pix_fmt yuv420p scene3.mp4
        
    - name: Combine scenes
      run: |
        cd temp
        echo "file 'scene1.mp4'" > filelist.txt
        echo "file 'scene2.mp4'" >> filelist.txt
        echo "file 'scene3.mp4'" >> filelist.txt
        ffmpeg -f concat -safe 0 -i filelist.txt -c copy combined.mp4
        ffmpeg -i combined.mp4 -vf "fade=in:0:30,fade=out:240:30" final_video.mp4
        
    - name: Upload video
      uses: actions/upload-artifact@v3
      with:
        name: generated-video-${{ github.run_number }}
        path: temp/final_video.mp4
        retention-days: 7
