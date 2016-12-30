This is the other tricky part of AlexaPi. I'm gonna put it up straight: doing this in AlexaPi is hard and there is no easy solution. There are mainly two reasons for this:

- Hardware. People have various audio hardware (soundcards, microphones) and probably each person has something that no other has. Therefore the input for the hotword detector is different. Also, the mic input levels are a factor and doing echo cancellation is hard, because some people use an on-board mic, some use PS3 Eye on a 2m cable away from the speakers who knows how and it's just impossible to do one thing that will work for at least the majority of the users. This is something people have to deal with themselves. Amazon's devices are all the same, well-defined and that's where they have a significant advantage.
- The recognition model. An universal model might not get the best results compared to a personal model, that's pretty obvious. If you want the best recognition for your hardware setup and your voice, you have to create your own model.

## Engines (soon to be updated)

### Pocketsphinx

This is a nice and popular open-source engine.

Useful resources:
- http://cmusphinx.sourceforge.net/wiki/faq
- https://pypi.python.org/pypi/pocketsphinx/0.1.3

### Snowboy

**NOT YET AVAILABLE IN ALEXAPI** (but soon)

Useful resources:
- https://snowboy.kitt.ai/
- https://github.com/Kitt-AI/snowboy
- old forks of AlexaPi that have implemented snowboy _instead_ of pocketsphinx