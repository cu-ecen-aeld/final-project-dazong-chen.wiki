# Overview
This page provides an overview of Chris's contribution to the Room Temperature Indicator project

# Video Outline
Link to the video:<br/>
[Click Here YOUTUBE](https://drive.google.com/file/d/1uKsOjtmue1THDuvb_2SL5XND3dJ3TZwX/view?usp=sharing)\
[Click Here GOOGLE DRIVE](https://drive.google.com/file/d/1uKsOjtmue1THDuvb_2SL5XND3dJ3TZwX/view?usp=sharing)\

## The video demonstrates:
- A systematic overview of both the client and the server.
- The video is in two parts
- A live video of the system and the correlation between the temperature and the PWM LED
- A screen capture of the server and client terminals

# Challenges
- Different versions of Buildroot produced vastly different results
- The file writing to the GPIO was simple and consistent, but file writing to the PWM only worked for export
- Utilizing strace and having more time would enable me to debug between the "echo" command and what I was writing to the file.
- I worked around this by calling system() and utilizing the "echo" command.

# Lessons Learnt
- Learned how to make a patch file for PWM and instantiate PWMCHIP0 and PWM0.
- Learned how to implement the client side and to parse through incoming data (string to float conversion via itof())
- Learned how to write to files in order to enable GPIO and PWM modules/pins.