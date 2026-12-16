---
title: Self-Hosting Rust on A Custom Kernel
timestamp: 2026-12-16T09:30:01
author:
published: true
show_related: true
description:
tags:
---

## Future

* [Rust on Telegram](/telegram)
* [Future events](https://live.code-maven.com/)
* [Rust Maven on LinkedIn](https://www.linkedin.com/showcase/rust-maven/home/?viewAsMember=true)


## Description

I built an operating system with a custom kernel that can run ssh, llama.cpp and some Linux software and I would like to showcase it and what I learned in the process: [Akuma](https://akuma.sh/) and [Akuma on GitHub](https://github.com/netoneko/akuma)

The most difficult part that brought the most progress was a journey to self host the kernel, being able to build it from source using Rust and cargo.

## Speaker

[Kirill Maksimov](https://www.linkedin.com/in/netoneko/) also on [GitHub](https://github.com/netoneko)

I am a software engineer from Tel Aviv. I did not intend to build an operating system but as things got going, I was interested how far I can push it and how hard can it be after all. I was interested in building a system that could modify and build itself and I got pretty far.

## Links

* [Akuma](https://akuma.sh/)
* [Akuma on GitHub](https://github.com/netoneko/akuma)
* [Akuma Live](https://live.akuma.sh)
* [Kirill Maksimov on LinkedIn](https://www.linkedin.com/in/netoneko/)
* [Kirill Maksimov on GitHub](https://github.com/netoneko)

{% youtube id="3asmTxi2By8" file="2026-12-15-Self-Hosting-Rust-on-A-Custom-Kernel-Kirill-Maksimov.mp4" %}

## Questions and comments
* How is this different from Redox OS?
* From Opensource Model you mention the thing just one clicked in my mind RECENTLY I DOWNLOADED https://magnitude.dev/benchmarks
   * It use SSD for Full model and then VRAM to run Active parameters to run QWEN4 35B A3B 3Bit model on my Mac mini M4 16GB.
   * I am getting 10 TOk/sec. Not too good, however better than FULL VRAM based setup which often crash because my system not able to handle the Load.
	FUN THING It used Rust for its Engine behind the scene...
* Are there any performance issues when running the kernel in WASM? Is everything single threaded?
* Tokio on bare metal: what does the reactor sit on when there is no epoll, and which parts of the Tokio API are unsupported?
* I think Redox is microkernel arch
* Comment: You are building Unikernels for specific application use cases. You might also want to look at MirageOS (from the OCaml ecosystem).
* Are you using the same model for both development and bugfixing/verification or mix of them?
* Need to drop off, thanks a lot for the presentation - super cool mix of tech inside it 💜
* 👋
* bye! thanks!
* I wanted to Ask about the are the Potential Usecases of thie Akuma Kernal on Bare metal in terms of Running DEAMON or Serverless On Demand executions of Pipelines.
    * Like I am working Harness Engine and Database Engine. how Akuma could enrich it?
* Can someone recommend local model for Rust development on DGX Spark?
* Thanks for the presentation.
* Thanks, have a good one.
* Thank you

## Transcript

1
00:00:02.009 --> 00:00:05.530
Gabor Szabo: So, hello and welcome to this new event.

2
00:00:05.530 --> 00:00:26.320
Gabor Szabo: to the Code Maven channel, and this event, of the… specifically this Rust event. My name is Gabor Szabo, I… I am from Israel, I organize these events because I think it's important to, share knowledge, and also, I really like people to… I really like to help people meet each other.

3
00:00:26.320 --> 00:00:36.580
Gabor Szabo: Even if it's online, but that gives the opportunity for everyone to meet also if you are in some distant location, not next to each other.

4
00:00:36.740 --> 00:00:54.480
Gabor Szabo: Kirill thank you very much for accepting the invitation and giving this presentation. We already met once, and we… I already heard this presentation once, or one version of this presentation, at an in-person event in Tel Aviv. It was really nice.

5
00:00:54.480 --> 00:01:05.060
Gabor Szabo: So I'm really happy that you're going to give it again, and I would like to thank everyone who joined us. We already had a little mingling session, so if you're watching on YouTube.

6
00:01:05.129 --> 00:01:22.419
Gabor Szabo: Sorry, you missed that, but that's only for people who are joining us, which actually reminds me that you can… under the video, if you're watching the video, under the video, you will find a link to all kinds of things about this event.

7
00:01:22.610 --> 00:01:27.580
Gabor Szabo: for example, a link to the profile of Kirill and all kinds of other things.

8
00:01:27.610 --> 00:01:39.030
Gabor Szabo: And you will also find a link to all of our future events. So if you're interested in any of the Rust or other events, just follow that link, and you will find something, and

9
00:01:39.030 --> 00:01:53.049
Gabor Szabo: You are welcome to join us, then you will have the opportunity to meet other people, have some conversation before the event, and what we are doing also after the presentation is over, after the questions are asked and answered.

10
00:01:53.050 --> 00:01:56.509
Gabor Szabo: We switched back to the,

11
00:01:56.540 --> 00:02:04.539
Gabor Szabo: Of the record version of this, and the people have a… will have a conversation about whatever people like to talk about.

12
00:02:04.870 --> 00:02:13.599
Gabor Szabo: So, with that said, I think, I said, I think enough, I've wasted your time enough, so let's go and, Kirill.

13
00:02:13.720 --> 00:02:15.930
Gabor Szabo: The stage is yours.

14
00:02:17.530 --> 00:02:19.020
Kirill Maksimov: Thank you, Gabor.

15
00:02:19.190 --> 00:02:21.450
Kirill Maksimov: Hi, my name is Kirill.

16
00:02:21.710 --> 00:02:24.359
Kirill Maksimov: I am from Israel.

17
00:02:24.650 --> 00:02:29.970
Kirill Maksimov: And today, I'm presenting a topic of self-hosting Rust kernel.

18
00:02:30.200 --> 00:02:37.920
Kirill Maksimov: Self-hosting in that sense means that the operating system can be compiled

19
00:02:38.020 --> 00:02:41.619
Kirill Maksimov: When you're running the operating system.

20
00:02:42.340 --> 00:02:49.720
Kirill Maksimov: And, for specific Rust hosting, there are significant challenges.

21
00:02:50.190 --> 00:02:55.480
Kirill Maksimov: Because it's way easier to run a C compiler than to run cargo.

22
00:02:57.620 --> 00:03:00.259
Kirill Maksimov: So, let's start with that.

23
00:03:00.700 --> 00:03:11.410
Kirill Maksimov: I had… So, this presentation was born from a week worth of experiments.

24
00:03:12.830 --> 00:03:27.069
Kirill Maksimov: because before, I was gonna give a presentation, I forgot all the pain of the self-hosting in the kernel, but because Rust was already pretty stable in my system.

25
00:03:27.070 --> 00:03:34.500
Kirill Maksimov: So I decided to bring myself through the world of pain.

26
00:03:35.540 --> 00:03:40.350
Kirill Maksimov: And, do a little bit of refactoring of my kernel.

27
00:03:40.710 --> 00:03:43.960
Kirill Maksimov: And the state of the kernel before that,

28
00:03:44.160 --> 00:03:47.110
Kirill Maksimov: was such that I could run it,

29
00:03:47.470 --> 00:03:51.620
Kirill Maksimov: on Arch 64. I launched it on Amazon.

30
00:03:51.820 --> 00:03:58.809
Kirill Maksimov: And I ran it on a couple computers at home after I ported it to AMD64.

31
00:04:01.130 --> 00:04:09.540
Kirill Maksimov: So, what I try to do, in… in the space of a week.

32
00:04:10.510 --> 00:04:15.449
Kirill Maksimov: was to answer the question, if I have a lot of code that already works.

33
00:04:16.570 --> 00:04:22.149
Kirill Maksimov: Can it be refactored by a small AI model?

34
00:04:22.380 --> 00:04:27.750
Kirill Maksimov: And if any results could be usable at all after that.

35
00:04:28.590 --> 00:04:37.799
Kirill Maksimov: And… Because… and the experiment was set up, and it was ran for about a week.

36
00:04:39.280 --> 00:04:49.540
Kirill Maksimov: Hmm… And in the end, I got to a new kernel that could have ran in KVM.

37
00:04:50.060 --> 00:04:57.830
Kirill Maksimov: So, the specific, so I tried to create the minimal kernel that you could use.

38
00:04:57.850 --> 00:05:16.120
Kirill Maksimov: in theory, that you could boot in KVM, that you can run on real hardware, you could boot it theoretically on real hardware outside KVM as well, but I wanted to answer the question if we could produce the smallest kernel possible.

39
00:05:16.340 --> 00:05:26.039
Kirill Maksimov: That would also run Rust, and that would be able to be assembled while running itself.

40
00:05:27.730 --> 00:05:38.220
Kirill Maksimov: So, before that, I was building… so, before I got to the first version of my kernel that was able to be compiled.

41
00:05:38.780 --> 00:05:42.120
Kirill Maksimov: It took me about, 7 months.

42
00:05:42.990 --> 00:05:52.849
Kirill Maksimov: And then, when I tried to extract the kernel that self-hosts Rust, it took me about 7 days.

43
00:05:54.380 --> 00:05:59.150
Kirill Maksimov: And… it was a pretty grueling process.

44
00:06:00.040 --> 00:06:03.939
Kirill Maksimov: Because to get there, you have to do a bunch of stuff.

45
00:06:07.420 --> 00:06:14.040
Kirill Maksimov: So, the process was set up that way that, I could incrementally

46
00:06:14.920 --> 00:06:20.640
Kirill Maksimov: I could incrementally work on the kernel,

47
00:06:22.830 --> 00:06:24.759
Kirill Maksimov: Okay, this is a bit boring.

48
00:06:25.010 --> 00:06:34.730
Kirill Maksimov: So there is… as a result, I could condense, the whole kernel to a very small, small crate.

49
00:06:35.340 --> 00:06:42.220
Kirill Maksimov: And this crate, could be downloaded from crates.io, but I'm too lazy to publish it.

50
00:06:42.770 --> 00:06:48.949
Kirill Maksimov: And, essentially, what I came up with is the idea of a platform kernel.

51
00:06:49.150 --> 00:06:59.660
Kirill Maksimov: Which means that from the source that I already have, I can build a bunch of kernels that run very specific things.

52
00:07:00.650 --> 00:07:13.179
Kirill Maksimov: And because, the… because if something can run cargo, in general, it can run Tokyo.

53
00:07:13.330 --> 00:07:16.630
Kirill Maksimov: I used Tokyo as a benchmark.

54
00:07:17.320 --> 00:07:21.520
Kirill Maksimov: For… for this. This is the Tokyo kernel that I built.

55
00:07:22.920 --> 00:07:29.120
Kirill Maksimov: So, this took me… About a week, of work?

56
00:07:30.340 --> 00:07:39.969
Kirill Maksimov: With… Couple of… very small models, like GLM, at the time 5.3 Flash.

57
00:07:40.950 --> 00:07:42.630
Kirill Maksimov: And…

58
00:07:43.330 --> 00:07:51.870
Kirill Maksimov: why I like the small models and why I like open models is because I think that maybe in the future we will have

59
00:07:51.990 --> 00:07:57.629
Kirill Maksimov: Something, that we can run, something similar on consumer hardware.

60
00:07:58.420 --> 00:08:04.989
Kirill Maksimov: And also, because most of the initial work that I did on my kernel on Acoma.

61
00:08:05.730 --> 00:08:09.649
Kirill Maksimov: It was done with the closed source models.

62
00:08:09.920 --> 00:08:22.340
Kirill Maksimov: And, since I like open source, I wanted to see if the open weights model models can perform to a similar degree.

63
00:08:23.910 --> 00:08:30.760
Kirill Maksimov: And… what I learned in the process.

64
00:08:31.690 --> 00:08:43.460
Kirill Maksimov: is that, every refactoring and every workload that I can use to… Enhance my kernel.

65
00:08:44.039 --> 00:08:54.750
Kirill Maksimov: will get me more benefits, because it exposes the underlying assumptions that I have, or that software has.

66
00:08:54.860 --> 00:08:57.480
Kirill Maksimov: About how the kernel works.

67
00:08:58.010 --> 00:09:05.729
Kirill Maksimov: Because different software exercises different parts in the kernel, it expects different things.

68
00:09:06.200 --> 00:09:16.200
Kirill Maksimov: And therefore, every new runtime that I'm trying to launch on this kernel exposes

69
00:09:16.370 --> 00:09:19.230
Kirill Maksimov: This lacking fee… this lack of features.

70
00:09:20.260 --> 00:09:23.589
Kirill Maksimov: And I have to mitigate it somehow.

71
00:09:25.950 --> 00:09:28.770
Kirill Maksimov: Okay, this is not very interesting.

72
00:09:38.010 --> 00:09:40.100
Kirill Maksimov: This is more… a bit more fun.

73
00:09:40.850 --> 00:09:42.390
Kirill Maksimov: So…

74
00:09:43.150 --> 00:09:52.559
Kirill Maksimov: there is a live demonstration that I hosted on live Akuma SH, because I have a few kernels that spring up from this project.

75
00:09:52.920 --> 00:09:56.920
Kirill Maksimov: I have a kernel that is the main one.

76
00:09:57.140 --> 00:10:03.500
Kirill Maksimov: I have a smaller kernel that runs Tokyo, and they have another kernel that runs the GVM.

77
00:10:04.260 --> 00:10:17.670
Kirill Maksimov: Which were built after I produced the initial presentation. And then I learned about the Unkernel project, by, some guy who launched Linux inside the browser.

78
00:10:18.450 --> 00:10:28.589
Kirill Maksimov: And I thought… Well, I already have a kernel, it's written in Rust, it's safe, mostly safe.

79
00:10:29.590 --> 00:10:35.330
Kirill Maksimov: Can I do the same? I knew that Linux was already launched in the browser.

80
00:10:36.960 --> 00:10:38.720
Kirill Maksimov: So I thought…

81
00:10:39.210 --> 00:10:47.620
Kirill Maksimov: why not do the same thing? So I ported the kernel to… I ported the kernel…

82
00:10:47.740 --> 00:10:55.720
Kirill Maksimov: to WASM, and launched it, the same way the internal guys did it.

83
00:10:56.440 --> 00:11:01.210
Kirill Maksimov: they are simulating, a processor, a CPU,

84
00:11:01.660 --> 00:11:04.709
Kirill Maksimov: That is Arch64 in the Wasm.

85
00:11:05.070 --> 00:11:10.199
Kirill Maksimov: And it's a real… it's a real kernel. It does all the real kernel things.

86
00:11:10.450 --> 00:11:15.249
Kirill Maksimov: it runs through Wasm, it can run on Node, or it can run in the browser.

87
00:11:17.620 --> 00:11:20.899
Kirill Maksimov: And as you can see.

88
00:11:21.170 --> 00:11:25.180
Kirill Maksimov: It can compile C, it can run Python.

89
00:11:25.890 --> 00:11:28.399
Kirill Maksimov: The interesting part about Python

90
00:11:28.710 --> 00:11:37.139
Kirill Maksimov: specifically, is that Python can also be written in Rust, there is Rust Python implementation.

91
00:11:37.810 --> 00:11:42.639
Kirill Maksimov: And… I thought that… because…

92
00:11:42.750 --> 00:11:44.820
Kirill Maksimov: I held how much rust?

93
00:11:45.070 --> 00:11:55.929
Kirill Maksimov: Can we… use… In the software stack, to, for… to do…

94
00:11:56.080 --> 00:12:04.500
Kirill Maksimov: to use the browser to open the Rust kernel compiled in WASM, And run it on the…

95
00:12:04.820 --> 00:12:07.580
Kirill Maksimov: Kernel that is running on the bare metal.

96
00:12:08.970 --> 00:12:16.900
Kirill Maksimov: So, the results… are… like… this.

97
00:12:18.470 --> 00:12:24.459
Kirill Maksimov: So this is the stack that I have. I have, I don't know, I have a script written in Python.

98
00:12:24.950 --> 00:12:29.910
Kirill Maksimov: That is running… Oh… As a binary.

99
00:12:30.070 --> 00:12:38.389
Kirill Maksimov: Well, I have a script that is executed by the Rust Python binary, that is a Linux binary, Arch64.

100
00:12:39.430 --> 00:12:43.229
Kirill Maksimov: That runs E on the…

101
00:12:43.660 --> 00:12:53.069
Kirill Maksimov: kernel that is compiled into Wasm, the kernel is written in Rust, Which runs on the browser.

102
00:12:53.430 --> 00:12:56.339
Kirill Maksimov: that is written in Rust, which is servo.

103
00:12:56.770 --> 00:13:01.490
Kirill Maksimov: built by Mozilla, a few years back.

104
00:13:01.650 --> 00:13:05.960
Kirill Maksimov: And now, it is hosted by Linux Foundation in Europe.

105
00:13:08.340 --> 00:13:15.970
Kirill Maksimov: Then there is the composer that, provides, like, the basic Waylands primitives.

106
00:13:16.600 --> 00:13:28.710
Kirill Maksimov: then there is the init system written in Rust, and then there is the kernel written in Rust. So most of the stack, most of the web stack that I use to validate this idea

107
00:13:28.910 --> 00:13:33.290
Kirill Maksimov: was written in Rust, besides… the JavaScript engine.

108
00:13:34.110 --> 00:13:45.440
Kirill Maksimov: But… because Servo is still using SpiderMonkey JavaScript Engine, that these… Written in C++.

109
00:13:45.740 --> 00:13:51.129
Kirill Maksimov: But I spent about a day, binding, patching out.

110
00:13:53.090 --> 00:14:00.479
Kirill Maksimov: C++ out of server and replacing it with BOA, which is the JavaScript runtime written in Rust.

111
00:14:01.080 --> 00:14:09.150
Kirill Maksimov: So, in this stack, if I launch it on my personal laptop that I checked,

112
00:14:09.900 --> 00:14:13.189
Kirill Maksimov: basically, I can have an operating system written in Rust.

113
00:14:13.320 --> 00:14:19.569
Kirill Maksimov: running in a browser written in Rust, on the bare metal kernel written in Rust.

114
00:14:20.010 --> 00:14:25.950
Kirill Maksimov: And this is a stack that I find, very funny.

115
00:14:28.590 --> 00:14:32.079
Kirill Maksimov: I think I can take some questions now.

116
00:14:32.400 --> 00:14:34.789
Kirill Maksimov: If there are any questions yet.

117
00:14:37.030 --> 00:14:39.570
Gabor Szabo: It's just me writing that people can ask questions.

118
00:14:40.130 --> 00:14:42.109
Kirill Maksimov: Okay, just wait.

119
00:14:42.250 --> 00:14:45.130
Kirill Maksimov: I, I, I, I just wait for the questions.

120
00:14:45.450 --> 00:14:46.160
Gabor Szabo: Okay.

121
00:14:46.950 --> 00:14:49.069
Gabor Szabo: I'll let you know when there are questions.

122
00:14:57.000 --> 00:14:58.240
Evgeny: Hi?

123
00:14:58.720 --> 00:15:03.960
Evgeny: I have… I have a question. My name is Eugene Evgeny.

124
00:15:04.350 --> 00:15:06.300
Evgeny: Alice, can I ask a question?

125
00:15:07.550 --> 00:15:08.560
Evgeny: No.

126
00:15:08.690 --> 00:15:18.560
Evgeny: Maybe I missed it, do, do you have, how, how full this Linux is? So, do you have the full binutils, or…

127
00:15:18.760 --> 00:15:20.120
Evgeny: Well, for example.

128
00:15:20.800 --> 00:15:22.669
Kirill Maksimov: Well, it, it runs…

129
00:15:23.010 --> 00:15:33.440
Kirill Maksimov: it runs Cargo, it runs Chrome, it runs, I don't know, a lot of Linux software. I don't support, all the syscalls.

130
00:15:33.700 --> 00:15:38.989
Kirill Maksimov: Actually, let me find it.

131
00:15:40.710 --> 00:15:41.420
Evgeny: Yeah, that's right.

132
00:15:41.420 --> 00:15:42.180
Kirill Maksimov: Yes, that, I agree.

133
00:15:42.180 --> 00:15:50.630
Evgeny: Maybe I miss it because of my internet connection, I missed first 5 minutes of your presentation. Yeah.

134
00:15:50.630 --> 00:15:54.579
Kirill Maksimov: So, I think the Linux itself…

135
00:15:54.860 --> 00:15:58.169
Kirill Maksimov: Well, it's not Linux, it's a custom kernel.

136
00:15:58.170 --> 00:15:59.580
Evgeny: Yeah. Different…

137
00:15:59.580 --> 00:16:04.710
Kirill Maksimov: different, so I have… a few kernels.

138
00:16:05.070 --> 00:16:12.419
Kirill Maksimov: That are doing different things. Let me find it, not the presentation.

139
00:16:19.510 --> 00:16:20.650
Kirill Maksimov: Right.

140
00:16:20.930 --> 00:16:25.869
Kirill Maksimov: So, this is the comparison table for the kernels.

141
00:16:26.390 --> 00:16:31.719
Kirill Maksimov: So, different kernels can run different things.

142
00:16:32.130 --> 00:16:42.729
Kirill Maksimov: And, like, the biggest kernel I use on my own machines, and it can run… it runs in bare metal, and it can be a KVM host.

143
00:16:43.550 --> 00:16:47.490
Kirill Maksimov: And the other kernels, they can be KVM guests.

144
00:16:48.300 --> 00:16:56.819
Kirill Maksimov: And there's another WASM kernel that runs in the browser. So, I can run… I validated that I can run,

145
00:16:57.130 --> 00:16:58.040
Kirill Maksimov: Chrome?

146
00:16:58.940 --> 00:17:07.870
Kirill Maksimov: And then I can launch the Rust kernel that is compiled in Wasm. So, for…

147
00:17:08.000 --> 00:17:12.780
Kirill Maksimov: I don't know how… the exact number of syscalls they have right now.

148
00:17:13.510 --> 00:17:16.210
Kirill Maksimov: I think it was about 180?

149
00:17:16.880 --> 00:17:25.520
Kirill Maksimov: But specifically to run cargo and Rust, you need about 120 syscalls.

150
00:17:26.630 --> 00:17:27.920
Evgeny: Okay, okay.

151
00:17:27.920 --> 00:17:30.899
Kirill Maksimov: This is, like, this is the bare minimum that you need to do.

152
00:17:31.190 --> 00:17:35.419
Kirill Maksimov: to successfully pretend that you're Linux.

153
00:17:37.470 --> 00:17:44.810
Kirill Maksimov: I mean, successfully… success… to successfully pretend that you're Linux to an extent, that cargo will work.

154
00:17:46.130 --> 00:17:47.969
Evgeny: Okay, got it, thank you.

155
00:17:49.440 --> 00:17:57.129
Evgeny: Definitely, we have to touch this solution, but it's very interesting. Thank you.

156
00:17:59.780 --> 00:18:05.660
Kirill Maksimov: Yeah, the challenges here are mostly about verification.

157
00:18:06.210 --> 00:18:08.980
Kirill Maksimov: Well… Mmm…

158
00:18:08.980 --> 00:18:13.209
Gabor Szabo: Now there are a bunch of questions when you have time, okay, in the chat.

159
00:18:14.060 --> 00:18:18.759
Kirill Maksimov: Yeah, like, how do I… Okay, I can stop presenting.

160
00:18:18.760 --> 00:18:23.520
Gabor Szabo: You can click… click on the chat. No, no, no, you can click on the chat on the… yeah, there.

161
00:18:29.320 --> 00:18:33.379
Gabor Szabo: Yeah, yeah, below. There is mine, my…

162
00:18:33.380 --> 00:18:35.419
Kirill Maksimov: How is it different from Redox?

163
00:18:35.820 --> 00:18:53.289
Kirill Maksimov: It's different from Redox because, it's a different operating system, I didn't read Redox code, I didn't want to use, their stuff. I was initially, interested in…

164
00:18:53.660 --> 00:19:11.319
Kirill Maksimov: I wasn't planning to write the kernel at all. I wanted to build an SSH service. And then I thought that SSH service is a bit boring, because it takes 5 minutes, so why not put SSH inside the kernel?

165
00:19:12.070 --> 00:19:16.730
Kirill Maksimov: And then I thought, why can't I have user space as well?

166
00:19:17.010 --> 00:19:28.719
Kirill Maksimov: And if you have user space, then… well, you kinda… I kinda wanted to run some programs that I know, so it snowballed from there.

167
00:19:28.880 --> 00:19:43.760
Kirill Maksimov: There wasn't a plan to actually build an operating system, or to build anything comparable to Redux. But I think, like, after a year of development, it may be comparable to Redox

168
00:19:45.160 --> 00:19:50.019
Kirill Maksimov: in… like, the… The capabilities, maybe.

169
00:19:52.910 --> 00:19:58.790
Kirill Maksimov: But Redox, by itself, I think it was designed as a…

170
00:19:59.060 --> 00:20:03.270
Kirill Maksimov: system for personal computers, I just wanted to run

171
00:20:03.670 --> 00:20:17.349
Kirill Maksimov: something. It was mostly, like, network-first operating system. That's what was interesting to me. And the graphics were built incidentally. They worked much later.

172
00:20:27.530 --> 00:20:30.820
Kirill Maksimov: Performance issues running a kernel in WASM.

173
00:20:31.640 --> 00:20:34.130
Kirill Maksimov: Well… I don't…

174
00:20:34.300 --> 00:20:41.829
Kirill Maksimov: run the kernel in WASM, because it's just… kernel in Wasm is just a gimmick, it's just,

175
00:20:42.250 --> 00:20:47.170
Kirill Maksimov: another platform, just to show it on the website.

176
00:20:48.430 --> 00:20:57.989
Kirill Maksimov: I run it on my personal machines. I run it on Macs via KVM.

177
00:20:58.100 --> 00:21:00.969
Kirill Maksimov: Not KVM, via HVF.

178
00:21:01.800 --> 00:21:04.270
Kirill Maksimov: the MAC virtualization.

179
00:21:04.820 --> 00:21:10.810
Kirill Maksimov: on QMO and on Lima, which is, like, the firecracker for Mac.

180
00:21:11.280 --> 00:21:21.719
Kirill Maksimov: I ran it on Firecracker on AMD KVM, both as a host and as a guest.

181
00:21:23.140 --> 00:21:30.310
Kirill Maksimov: And the KVM implementation was built also by a Chinese model from the specs.

182
00:21:32.750 --> 00:21:41.359
Kirill Maksimov: So, like, I don't know the WASM… specific was in performance, because I was not optimizing it.

183
00:21:41.800 --> 00:21:47.050
Kirill Maksimov: And WASM is not, like, a real target for me.

184
00:22:07.330 --> 00:22:14.420
Kirill Maksimov: But the main idea that I got from it, I guess, well, there were a few ideas.

185
00:22:14.710 --> 00:22:20.769
Kirill Maksimov: One of them is that I just like running stuff.

186
00:22:21.330 --> 00:22:29.139
Kirill Maksimov: And I think the weirder and the more deranged workload you can run, the more stable your system will be.

187
00:22:29.590 --> 00:22:33.820
Kirill Maksimov: That is my personal opinion.

188
00:22:34.100 --> 00:22:47.420
Kirill Maksimov: And at some point, after building the Tokyo kernel, the kernel that can run Tokyo, I thought, how much code would it really be? How much code would it really take to run JVM?

189
00:22:48.740 --> 00:22:53.110
Kirill Maksimov: So… Anyone wants to make a guess?

190
00:22:57.770 --> 00:22:59.369
Nikita Bishonen: Like, how long it took?

191
00:22:59.680 --> 00:23:09.600
Kirill Maksimov: No, no, how much code does it take to… like, what's the difference in code between running Tokyo and running a GVM?

192
00:23:10.490 --> 00:23:12.710
Nikita Bishonen: I… I can… lines of code, yeah?

193
00:23:12.710 --> 00:23:13.480
Kirill Maksimov: Yeah.

194
00:23:14.400 --> 00:23:15.660
Nikita Bishonen: 20 times more?

195
00:23:17.360 --> 00:23:26.350
Kirill Maksimov: Not really, but it's… okay, so, surprisingly, it's about… it's about 1800 lines of code.

196
00:23:26.780 --> 00:23:29.400
Kirill Maksimov: It's a very small difference.

197
00:23:29.970 --> 00:23:36.430
Kirill Maksimov: I have, a write-up on my website.

198
00:23:36.600 --> 00:23:40.260
Kirill Maksimov: About, running, like, building it?

199
00:23:40.620 --> 00:23:47.870
Kirill Maksimov: But basically, the difference is not that much. All I needed to do, I think, was to…

200
00:23:48.780 --> 00:23:51.669
Kirill Maksimov: Enable executable memory in the kernel.

201
00:23:52.580 --> 00:23:54.940
Kirill Maksimov: And it wasn't very difficult.

202
00:23:56.250 --> 00:24:02.149
Kirill Maksimov: And it was so the JIT could work, just-in-time compilation.

203
00:24:02.860 --> 00:24:09.789
Kirill Maksimov: So, I thought that it would be funny to run a closure and Scala on it.

204
00:24:10.170 --> 00:24:12.350
Kirill Maksimov: And… it does work.

205
00:24:13.270 --> 00:24:21.129
Kirill Maksimov: So that's pretty… that was pretty surprising for me, but… I think…

206
00:24:21.540 --> 00:24:25.410
Kirill Maksimov: that, Rust helped me a lot.

207
00:24:26.090 --> 00:24:34.479
Kirill Maksimov: Specifically with the host-level testing, because you can move a lot of

208
00:24:34.970 --> 00:24:41.910
Kirill Maksimov: stuff into the host tests if you split things into crates.

209
00:24:42.470 --> 00:24:48.139
Kirill Maksimov: So, I started with, basically, a monolith.

210
00:24:49.090 --> 00:24:55.069
Kirill Maksimov: And then, when I got to the self-hosting part, I think the self-hosting was…

211
00:24:55.420 --> 00:24:59.519
Kirill Maksimov: The pivotal moment for the kernel itself.

212
00:24:59.920 --> 00:25:08.320
Kirill Maksimov: Because… Before you can compile the kernel, when you run your own system.

213
00:25:08.560 --> 00:25:12.190
Kirill Maksimov: Your system is kind of… still…

214
00:25:12.940 --> 00:25:19.770
Kirill Maksimov: It's still a toy. Well, it is a toy, regardless, but…

215
00:25:20.480 --> 00:25:28.260
Kirill Maksimov: If you can make it… A development environment.

216
00:25:28.560 --> 00:25:32.889
Kirill Maksimov: Then you have a better goal to work towards, too.

217
00:25:33.090 --> 00:25:34.130
Kirill Maksimov: And…

218
00:25:34.240 --> 00:25:43.029
Kirill Maksimov: If you're building a development environment, then it will be… it will… it will stabilize and will improve your system.

219
00:25:43.190 --> 00:25:56.810
Kirill Maksimov: So, the moment the self-hosting became stable, when I could stably run cargo, then…

220
00:25:57.060 --> 00:25:59.190
Kirill Maksimov: Everything else became easier.

221
00:26:01.110 --> 00:26:09.429
Kirill Maksimov: But I have a bunch of things that I had to do to stabilize the system.

222
00:26:09.610 --> 00:26:14.130
Kirill Maksimov: And I would say that I'm not very happy with the amount of codes.

223
00:26:14.290 --> 00:26:15.520
Kirill Maksimov: that exists.

224
00:26:15.980 --> 00:26:29.000
Kirill Maksimov: Because it's about… It's about 150K lines of code, including drivers across, like, a few architectures.

225
00:26:29.540 --> 00:26:36.530
Kirill Maksimov: But I still think it's quite a lot, and I don't think it can be reduced

226
00:26:36.720 --> 00:26:42.450
Kirill Maksimov: it's pretty difficult to… to reduce the amount of code. It's pretty condensed.

227
00:26:43.200 --> 00:26:50.979
Kirill Maksimov: And the ultimate goal would be to write everything in SafeRust.

228
00:26:51.430 --> 00:26:58.720
Kirill Maksimov: But unfortunately, only 99.3% of production code is in SafeRust.

229
00:26:59.190 --> 00:27:02.010
Kirill Maksimov: I am striving to do better.

230
00:27:02.150 --> 00:27:14.989
Kirill Maksimov: But it's pretty difficult, it takes, like, constant refactorings, and I have… I adopted Like, a budget approach?

231
00:27:15.390 --> 00:27:19.020
Kirill Maksimov: Which means that before the merges, I…

232
00:27:19.280 --> 00:27:26.520
Kirill Maksimov: I scan my code for, I don't know, for unsafe places, for mutables, and so on.

233
00:27:26.710 --> 00:27:31.620
Kirill Maksimov: And each new one has to be explained.

234
00:27:31.960 --> 00:27:37.920
Kirill Maksimov: Most of the crates… are written, say, Rust anyways.

235
00:27:38.060 --> 00:27:50.399
Kirill Maksimov: And I'm trying to expand the coverage. But obviously, like, the… the crates that are extremely close to metal, like memory switching.

236
00:27:51.570 --> 00:28:01.340
Kirill Maksimov: like, some of the… I think concurrency, some of it, some primitives, they're still unsafe.

237
00:28:01.840 --> 00:28:05.580
Kirill Maksimov: And… but the number is going down.

238
00:28:06.580 --> 00:28:10.000
Kirill Maksimov: So, the budgeting has paid off.

239
00:28:14.100 --> 00:28:17.279
Kirill Maksimov: So, I'm… if you guys have some more questions, maybe?

240
00:28:21.790 --> 00:28:32.380
Nikita Bishonen: I have a question, but I don't know if it's big enough, maybe it's better to discuss after, and it's exactly about the problem you're describing with

241
00:28:33.230 --> 00:28:37.099
Nikita Bishonen: amount of code, and I think complexity of the code base.

242
00:28:37.300 --> 00:28:47.860
Nikita Bishonen: That agents bring, When senior developers do code by hand, and what we did before, we somehow… kept…

243
00:28:50.480 --> 00:28:55.510
Nikita Bishonen: This metrics for complexity inside our head, and we're able to…

244
00:28:55.650 --> 00:29:04.220
Nikita Bishonen: Maybe intuitively understand that, no, it's… this solution is becoming too complex, I need to simplify it.

245
00:29:04.350 --> 00:29:10.499
Nikita Bishonen: And for Asians, It's not the problem. They seem to not feel it.

246
00:29:10.920 --> 00:29:12.200
Nikita Bishonen: And they…

247
00:29:12.880 --> 00:29:20.120
Nikita Bishonen: boost the amount of code and the complexity. The question is, have you succeeded to find

248
00:29:20.510 --> 00:29:22.580
Nikita Bishonen: Something cut out of the box?

249
00:29:22.850 --> 00:29:28.430
Nikita Bishonen: That were… was really helping During these experiments.

250
00:29:28.550 --> 00:29:42.540
Nikita Bishonen: That somehow give instant feedback to the models, without at the same time writing your own scripts or metrics, and own solution around the project.

251
00:29:42.790 --> 00:29:44.489
Nikita Bishonen: To limit it yourself.

252
00:29:46.630 --> 00:29:59.420
Kirill Maksimov: No, I didn't find anything specific, because I wasn't… well, first of all, first of all, I wasn't looking, and second, I was, experimenting, like, these tools were pretty new.

253
00:30:00.000 --> 00:30:04.650
Kirill Maksimov: I started the project in the beginning of last year.

254
00:30:05.740 --> 00:30:07.660
Kirill Maksimov: And…

255
00:30:07.790 --> 00:30:17.459
Kirill Maksimov: I wasn't sure that AI would be able to build an operating system. So… and it can build an operating system. And the question was.

256
00:30:17.580 --> 00:30:20.940
Kirill Maksimov: If it can, then how reliably can it be done?

257
00:30:21.110 --> 00:30:29.559
Kirill Maksimov: So, the reliability became one of the focal points of the project.

258
00:30:29.930 --> 00:30:35.520
Kirill Maksimov: Because, as we all know, at some point, you will get, like, your…

259
00:30:35.770 --> 00:30:39.920
Kirill Maksimov: Code will rot to a degree when fixing it.

260
00:30:40.100 --> 00:30:47.339
Kirill Maksimov: Will require, like, will require more effort than fixing the underlying problem.

261
00:30:47.730 --> 00:30:48.880
Kirill Maksimov: So…

262
00:30:49.080 --> 00:30:54.769
Kirill Maksimov: At some point, you have to do some real engineering, you have to dive in, and you have to understand what's going on.

263
00:30:56.630 --> 00:31:01.279
Kirill Maksimov: I think that… Even if agents…

264
00:31:01.550 --> 00:31:06.510
Kirill Maksimov: bring complexity. First of all, you can always,

265
00:31:06.690 --> 00:31:13.540
Kirill Maksimov: I think the most important part is to question the solutions?

266
00:31:16.610 --> 00:31:24.430
Kirill Maksimov: And to build your own intuition. But also just do the minimal amount of stuff you can get away with.

267
00:31:25.050 --> 00:31:31.229
Kirill Maksimov: Because, I did not include anything

268
00:31:31.350 --> 00:31:34.209
Kirill Maksimov: that I didn't need to use myself.

269
00:31:35.570 --> 00:31:47.939
Kirill Maksimov: So, that's… that shrank the workload significantly, I think. And also, because I'm lazy, and I don't want to deal with millions of lines of code.

270
00:31:48.210 --> 00:31:54.250
Kirill Maksimov: I think 150K is big enough. Like, I wish it was smaller.

271
00:31:54.580 --> 00:31:56.599
Kirill Maksimov: But it isn't.

272
00:31:57.440 --> 00:32:07.089
Kirill Maksimov: And also, as you… The agents will bring complexity, and they will bring duplication, and they will bring…

273
00:32:07.270 --> 00:32:17.890
Kirill Maksimov: a huge amount of bugs. So, for example, the amount of bug fixes right now is… 1792.

274
00:32:18.690 --> 00:32:20.030
Kirill Maksimov: For the whole year.

275
00:32:20.400 --> 00:32:21.620
Kirill Maksimov: So.

276
00:32:21.720 --> 00:32:28.030
Kirill Maksimov: it's… it's a lot of bug fixes. And all of them were… like, all these bugs come from AI.

277
00:32:28.140 --> 00:32:36.689
Kirill Maksimov: And all the… most of the fixes come from AI. So the question is how to stop the bugs from accumulating.

278
00:32:37.230 --> 00:32:49.410
Kirill Maksimov: And how to… Make the development so stable that There are no… No dips.

279
00:32:49.580 --> 00:32:51.969
Kirill Maksimov: And… no regressions.

280
00:32:53.760 --> 00:32:57.119
Kirill Maksimov: And my solution was to…

281
00:32:57.800 --> 00:33:04.850
Kirill Maksimov: Just track a bunch of metrics that maybe are not directly associated with code quality.

282
00:33:05.220 --> 00:33:14.210
Kirill Maksimov: But, me… but they do… Make you more disciplined.

283
00:33:16.300 --> 00:33:21.210
Kirill Maksimov: So, like, avoiding mutations, avoiding unsafes.

284
00:33:23.540 --> 00:33:28.740
Kirill Maksimov: Splitting things into crates, moving tests from,

285
00:33:29.030 --> 00:33:33.329
Kirill Maksimov: E2Vs to unions that can be self-hosted.

286
00:33:33.540 --> 00:33:34.790
Kirill Maksimov: Stuff like that.

287
00:33:36.130 --> 00:33:41.720
Kirill Maksimov: I worked a lot on shorting the feedback loop, because then…

288
00:33:43.240 --> 00:33:57.729
Kirill Maksimov: If it's easy for an agent to iterate, it will make less mistakes, or even if it doesn't make less mistakes, you… it will find the solution faster.

289
00:33:58.900 --> 00:34:04.410
Kirill Maksimov: Like, you… you yourself, you set the verification target.

290
00:34:05.280 --> 00:34:07.470
Kirill Maksimov: And you set the stop condition.

291
00:34:14.350 --> 00:34:19.340
Kirill Maksimov: But I was test… I did some tests, on the intuition.

292
00:34:19.820 --> 00:34:22.159
Kirill Maksimov: And…

293
00:34:22.949 --> 00:34:39.240
Kirill Maksimov: my results were pretty good. I think the last time I checked, and I… specifically, like, how good my guesses were about the codebase, and they were good about maybe 78% of the time, which is better than 50%.

294
00:34:39.590 --> 00:34:41.629
Kirill Maksimov: Which is pretty nice.

295
00:34:42.120 --> 00:34:49.060
Kirill Maksimov: And, like, experience or remembering stuff helps a lot. For example.

296
00:34:50.570 --> 00:34:54.339
Kirill Maksimov: I was, trying to make…

297
00:34:54.760 --> 00:35:01.219
Kirill Maksimov: sound work in Chrome on metal, and

298
00:35:01.730 --> 00:35:07.860
Kirill Maksimov: I picked to implement OSS as the smallest sound solution?

299
00:35:08.330 --> 00:35:17.239
Kirill Maksimov: And then, I ran into the same bugs that OSS had, like, in 2001, when they started… when everyone was moving to ALSA.

300
00:35:19.350 --> 00:35:28.680
Kirill Maksimov: And… the agents are sometimes just not that good at building stuff, like, they are very good.

301
00:35:28.950 --> 00:35:34.799
Kirill Maksimov: And they think they're better than an average person, but in the end,

302
00:35:35.550 --> 00:35:42.490
Kirill Maksimov: like, I just had a bug that had badly ordered locks that would…

303
00:35:42.610 --> 00:35:53.219
Kirill Maksimov: freeze the kernel because Chrome tried to access the same device twice. And it's a stupid bug that a human would make.

304
00:35:53.380 --> 00:35:56.490
Kirill Maksimov: and that the AI made, and they would…

305
00:35:56.700 --> 00:36:07.420
Kirill Maksimov: I came up with a theory because that was the same bug that was in Linux in 2001. Like, it wasn't a bug in Linux, because in Linux it wouldn't have frozen your kernel.

306
00:36:07.580 --> 00:36:12.649
Kirill Maksimov: But your sound still didn't work, and, like, the underlying issue is the same.

307
00:36:17.040 --> 00:36:19.450
Kirill Maksimov: So, I hope I answered your questions.

308
00:36:20.810 --> 00:36:24.709
Nikita Bishonen: Yes, thank you. It was interesting to hear your experience with it.

309
00:36:26.200 --> 00:36:28.990
Kirill Maksimov: Okay, so there is a question about unikernels.

310
00:36:29.500 --> 00:36:35.339
Kirill Maksimov: I am not building a unikernel, it's not a unikernel. I think unikernels are very cool.

311
00:36:35.860 --> 00:36:41.389
Kirill Maksimov: But they're fundamentally… less safe?

312
00:36:42.640 --> 00:36:45.169
Kirill Maksimov: And, like, everyone knows that.

313
00:36:46.570 --> 00:36:56.920
Kirill Maksimov: If you don't have user space, then you don't have a very useful boundary for… for security.

314
00:36:58.330 --> 00:37:18.300
Kirill Maksimov: And ideally, like, right now, we live in a world which is very… like, the security is in a very sad state, and ideally, I would like to have as many barriers for software as possible that would have to jump to break something.

315
00:37:18.770 --> 00:37:27.379
Kirill Maksimov: So, I mean, KVM, and containers, and Firecracker, and everything on top of that.

316
00:37:27.610 --> 00:37:34.649
Kirill Maksimov: So, I… The unikernel, it's a… I do like the idea.

317
00:37:35.130 --> 00:37:41.040
Kirill Maksimov: But I don't like the putting user stuff in kernel space.

318
00:37:42.020 --> 00:37:43.740
Kirill Maksimov: I think it's a bit too much.

319
00:37:55.810 --> 00:38:02.239
Kirill Maksimov: I'm ready to take more questions, or I can talk a little bit more about the system.

320
00:38:05.920 --> 00:38:11.489
Gabor Szabo: I think you can go on talking about the system. I mean, you have more slides, no?

321
00:38:11.920 --> 00:38:13.719
Kirill Maksimov: No, not really.

322
00:38:13.720 --> 00:38:14.260
Gabor Szabo: Oh, okay.

323
00:38:14.360 --> 00:38:16.690
Kirill Maksimov: I ran through all my slides.

324
00:38:22.400 --> 00:38:28.110
Gabor Szabo: So you can talk a little bit more about the system, and then in the meantime, maybe people will have questions.

325
00:38:29.930 --> 00:38:30.999
Gabor Szabo: He goes, he's to death.

326
00:38:32.330 --> 00:38:38.499
Kirill Maksimov: Yeah, so I… I'm mostly using it to… to do experiments.

327
00:38:38.760 --> 00:38:42.149
Kirill Maksimov: And to just run it on my own laptop.

328
00:38:46.090 --> 00:38:53.960
Kirill Maksimov: I use Alpine as a user space. I checked that, Gentle works as well.

329
00:38:56.790 --> 00:39:07.689
Kirill Maksimov: Unfortunately, to get Jen to working on this kernel, I had to improve Python compatibility, but it already worked for the most part.

330
00:39:07.960 --> 00:39:10.890
Kirill Maksimov: Because Python is easier to run than Rust.

331
00:39:11.220 --> 00:39:15.970
Kirill Maksimov: So when Rust was ready, I wasn't check… I never checked Python.

332
00:39:16.450 --> 00:39:25.329
Kirill Maksimov: But then I… when Rust started to work, I checked, and Golang also worked, and Python worked as well.

333
00:39:28.040 --> 00:39:36.890
Kirill Maksimov: I think I have a great document somewhere… About… development issues.

334
00:39:39.430 --> 00:39:40.669
Kirill Maksimov: Let me find it…

335
00:39:58.990 --> 00:40:03.640
Kirill Maksimov: Okay, 700… 93.

336
00:40:04.170 --> 00:40:06.029
Kirill Maksimov: bug fixes.

337
00:40:09.710 --> 00:40:17.290
Kirill Maksimov: So… And there is a breakdown for, all the categories.

338
00:40:18.740 --> 00:40:26.430
Kirill Maksimov: the… I would say my most hated category Ease… Probably…

339
00:40:30.100 --> 00:40:31.959
Kirill Maksimov: Probably the scheduler.

340
00:40:36.430 --> 00:40:37.350
Kirill Maksimov: Yeah.

341
00:40:38.410 --> 00:40:42.380
Kirill Maksimov: It's, it's, it's very annoying. Schedler, and SMP.

342
00:40:42.760 --> 00:40:47.580
Kirill Maksimov: These are… The most annoying things to work on.

343
00:40:48.130 --> 00:40:52.549
Kirill Maksimov: And to get around that, I have built

344
00:40:53.360 --> 00:41:00.530
Kirill Maksimov: a bunch of tests and probes that basically replicate the calls from the software I wanted to run.

345
00:41:00.770 --> 00:41:12.690
Kirill Maksimov: So, for example, if it was, if it was Tokyo, then I had a Tokyo probe that simulated all the syscalls that the Tokyo… typical Tokyo app would do.

346
00:41:13.300 --> 00:41:16.340
Kirill Maksimov: And I would run it until it passes.

347
00:41:16.950 --> 00:41:19.590
Kirill Maksimov: And then I would have to…

348
00:41:22.990 --> 00:41:24.590
Kirill Maksimov: Leave with the results.

349
00:41:26.950 --> 00:41:32.759
Kirill Maksimov: Also, I got… I did a few major refactorings.

350
00:41:37.370 --> 00:41:41.629
Kirill Maksimov: And I got to about, I don't know, 160 crates.

351
00:41:41.920 --> 00:41:53.799
Kirill Maksimov: But these crates, they were created, they were extracted from the code that was mostly already written, or when a new opportunity to extract,

352
00:41:54.410 --> 00:41:57.150
Kirill Maksimov: a rose, I would take it.

353
00:41:58.480 --> 00:42:07.929
Kirill Maksimov: Because… It's… it is… funny that Rust… Take so long to build.

354
00:42:08.070 --> 00:42:14.230
Kirill Maksimov: It's very unfortunate. It's funny that for everything there is a crate.

355
00:42:14.680 --> 00:42:17.520
Kirill Maksimov: But… it is a good system.

356
00:42:17.970 --> 00:42:22.719
Kirill Maksimov: And the build system in Rust really helped me a lot.

357
00:42:23.210 --> 00:42:26.820
Kirill Maksimov: To streamline the operations.

358
00:42:29.890 --> 00:42:34.530
Kirill Maksimov: I would say… Yeah.

359
00:42:39.760 --> 00:42:41.660
Kirill Maksimov: Yep, so this is,

360
00:42:44.870 --> 00:42:46.050
Kirill Maksimov: Okay, so…

361
00:42:49.720 --> 00:42:52.820
Kirill Maksimov: So here is the system,

362
00:42:53.000 --> 00:42:55.739
Kirill Maksimov: that runs on KVM right now.

363
00:42:56.410 --> 00:42:58.720
Kirill Maksimov: Here it's compiling the kernel.

364
00:42:59.540 --> 00:43:03.449
Kirill Maksimov: We can see the username, and so on.

365
00:43:07.130 --> 00:43:08.680
Nikita Bishonen: Can I ask a question?

366
00:43:09.470 --> 00:43:10.480
Kirill Maksimov: Yeah, sure.

367
00:43:12.190 --> 00:43:25.430
Nikita Bishonen: for example, to make the fast food webcoop, I was experimenting with, Masso and glypsy and, boldman versus Native,

368
00:43:25.700 --> 00:43:29.699
Nikita Bishonen: Compilation, but it's all about backend development.

369
00:43:29.880 --> 00:43:34.770
Nikita Bishonen: Here in this, low-level system, We have a project.

370
00:43:36.180 --> 00:43:43.379
Nikita Bishonen: How do you… optimize, the linking and compilation.

371
00:43:43.920 --> 00:43:52.320
Nikita Bishonen: To shorten this feedback loop, so agents will not wait, without doing anything until Rust compiler will do the work.

372
00:43:52.760 --> 00:44:01.140
Kirill Maksimov: Well, it's… it doesn't take so much time to build, really. Like, it takes a minute and a half, so I don't really have this problem.

373
00:44:01.480 --> 00:44:07.659
Kirill Maksimov: And if it's already cached, then it takes even less.

374
00:44:10.310 --> 00:44:20.270
Kirill Maksimov: But I do… but I do feel like I get a bit too many things… like, I got some scroll to,

375
00:44:20.630 --> 00:44:28.609
Kirill Maksimov: In terms of compatibility, because I got to run the JVM, and now I have to support JVM.

376
00:44:28.800 --> 00:44:30.469
Kirill Maksimov: And this is a bit annoying.

377
00:44:30.810 --> 00:44:38.089
Kirill Maksimov: Because… and I have 3 platforms, which is Arch64 and IMD64 and Wasm.

378
00:44:38.280 --> 00:44:47.200
Kirill Maksimov: let's say Wasm is more or less irrelevant, it's just a gimmick to show in the browser, but the first two.

379
00:44:47.520 --> 00:44:52.440
Kirill Maksimov: There is a lot of tests they need to do before merging domain.

380
00:44:52.800 --> 00:44:58.720
Kirill Maksimov: And I do need to optimize, but I do need to optimize the test time, not the build time.

381
00:44:58.940 --> 00:45:02.069
Kirill Maksimov: As you can see, the build time is, like, 2 minutes.

382
00:45:03.990 --> 00:45:05.780
Kirill Maksimov: Not… not a real issue.

383
00:45:08.640 --> 00:45:09.370
Kirill Maksimov: Yep.

384
00:45:09.580 --> 00:45:17.229
Kirill Maksimov: I had to pretend that it's Linux, because some of… This Linux…

385
00:45:17.420 --> 00:45:20.380
Kirill Maksimov: Specifically, this one comes from BusyBox.

386
00:45:20.710 --> 00:45:23.780
Kirill Maksimov: And this is the actual name of the system.

387
00:45:24.210 --> 00:45:27.819
Kirill Maksimov: But I think for some…

388
00:45:28.880 --> 00:45:32.639
Kirill Maksimov: programs, I need to specifically, like, fake the UNAME.

389
00:45:34.100 --> 00:45:35.480
Kirill Maksimov: It is an option.

390
00:45:38.940 --> 00:45:46.120
Kirill Maksimov: There's another question… Am I using the same model both for development and bug fixing, or a mix?

391
00:45:46.360 --> 00:45:54.789
Kirill Maksimov: Well… I use a mix, but it's more of a convenience thing, really.

392
00:45:55.060 --> 00:46:00.790
Kirill Maksimov: I used a lot of… anthropic models.

393
00:46:00.940 --> 00:46:07.060
Kirill Maksimov: But my, my experiments, I mostly ran with GLM,

394
00:46:07.750 --> 00:46:12.470
Kirill Maksimov: Because it's open weight, it has good inference.

395
00:46:12.700 --> 00:46:16.989
Kirill Maksimov: And it's pretty cheap. But I would say that…

396
00:46:17.680 --> 00:46:23.720
Kirill Maksimov: Anthropic is cheaper than official Chinese GLO.

397
00:46:24.090 --> 00:46:26.610
Kirill Maksimov: Like, you get more usage out of it.

398
00:46:26.910 --> 00:46:28.240
Kirill Maksimov: easily.

399
00:46:30.200 --> 00:46:35.709
Kirill Maksimov: I don't think the models specifically are important that much.

400
00:46:37.040 --> 00:46:44.269
Kirill Maksimov: Because I think, more or less, in the end, they will arrive to the same, to the same result.

401
00:46:51.850 --> 00:46:55.920
Kirill Maksimov: Like, the open walls are less capable, But…

402
00:46:56.210 --> 00:47:09.630
Kirill Maksimov: I do like to test on smaller models, because they also can do very decent kernel work. Like, most of my experiments were done on GLM specifically, and on the weak versions of it.

403
00:47:11.330 --> 00:47:19.100
Kirill Maksimov: the problem with them is more, like, the cognitive toll, like, it's soul-crushing to manage them. It's annoying.

404
00:47:19.370 --> 00:47:28.449
Kirill Maksimov: And I do not recommend it. But, like, as models, they're great. Your sanity might suffer afterwards.

405
00:47:47.850 --> 00:47:49.400
Kirill Maksimov: Any more questions?

406
00:47:59.190 --> 00:48:02.399
Gabor Szabo: It seems that people ran out of their immediate questions.

407
00:48:03.540 --> 00:48:08.959
Gabor Szabo: So… If you don't have anything more pre- to present, then, like.

408
00:48:08.960 --> 00:48:14.250
Kirill Maksimov: No, not really, I think, it's pretty self-explanatory.

409
00:48:14.580 --> 00:48:21.099
Evgeny: Yeah, Sarah, I have a small question, another question,

410
00:48:21.220 --> 00:48:31.169
Evgeny: maybe I also missed the answer in the beginning, but, what are the usage examples of it? How you…

411
00:48:31.510 --> 00:48:34.009
Evgeny: If I understand you right, it's,

412
00:48:34.680 --> 00:48:41.529
Evgeny: You, you can run it, run the Linux, you know, take this kernel on WebAssembly, yes?

413
00:48:42.380 --> 00:48:50.350
Kirill Maksimov: No, it's a kernel and trust, it runs on bare metal, it's… the WebAssembly is only the presentation here.

414
00:48:50.880 --> 00:48:51.740
Evgeny: This is the way.

415
00:48:51.740 --> 00:49:07.140
Kirill Maksimov: The actual kernel runs on a machine, like, on the same laptop that I'm running right now. Right now, I'm running Linux, but most of the time, I'm running Akuma, my own kernel.

416
00:49:07.950 --> 00:49:12.720
Evgeny: Okay. So, and it's,

417
00:49:13.420 --> 00:49:25.790
Evgeny: From the user side, you said that it's not fully compatible with the common Linux kernel, yes?

418
00:49:26.510 --> 00:49:37.650
Kirill Maksimov: Yeah, like, I'm sure it lacks a bunch of syscalls, because Linux has, like, 320 syscalls, I probably have 180.

419
00:49:37.650 --> 00:49:41.639
Evgeny: No, no, no, not all of them are usable, actually.

420
00:49:41.640 --> 00:49:45.869
Kirill Maksimov: Yeah, not all of them you need, and I only implement what I need.

421
00:49:45.870 --> 00:49:56.269
Evgeny: Yeah, yeah, yeah, I understand that. I'm asking what you use it to… so that, you use it in the proposal on your bare metal machine?

422
00:49:56.510 --> 00:49:57.250
Evgeny: Yeah.

423
00:49:57.250 --> 00:49:59.080
Kirill Maksimov: He uses the white machines.

424
00:49:59.220 --> 00:49:59.910
Evgeny: Okay.

425
00:50:00.130 --> 00:50:01.860
Evgeny: Hi, that's great, thank you.

426
00:50:09.500 --> 00:50:16.389
Gabor Szabo: Okay, I think, I think we can end the video now, the recording at least.

427
00:50:16.510 --> 00:50:26.550
Gabor Szabo: And then we can stay on, whoever is here, you can stay on, and we can keep on the conversation without the recording.

428
00:50:26.930 --> 00:50:36.430
Gabor Szabo: Probably there are some people who will want to ask questions, maybe not related directly to this, or… or just without a video recording.

429
00:50:36.860 --> 00:50:43.529
Kirill Maksimov: My friend texted me that he ran it on DGXpark on Firecracker.

430
00:50:44.880 --> 00:50:56.449
Kirill Maksimov: And there was someone in France who was building his own compositor that he was trying… I've seen a screenshot of, like, a custom compositor running on this kernel.

431
00:50:56.800 --> 00:51:00.539
Kirill Maksimov: Before I started working on my own composition.

432
00:51:01.350 --> 00:51:03.860
Kirill Maksimov: I think a couple of people did launch it.

433
00:51:05.230 --> 00:51:06.190
Gabor Szabo: Interesting.

434
00:51:06.390 --> 00:51:07.739
Gabor Szabo: That felt interesting.

435
00:51:08.180 --> 00:51:09.899
Gabor Szabo: Scary, but interesting.

436
00:51:11.110 --> 00:51:12.100
Gabor Szabo: Yeah.

437
00:51:14.360 --> 00:51:25.630
Gabor Szabo: Okay, so I think we can close the session for now, or the recording for now. So, Kirill, thank you very much for the presentation.

438
00:51:25.810 --> 00:51:34.600
Gabor Szabo: It was excellent, like, earlier. And I think, thank also for everyone who, who were, who were here and who asked questions.

439
00:51:35.120 --> 00:51:38.500
Gabor Szabo: And also to the people who didn't ask questions, just listened.

440
00:51:38.850 --> 00:51:44.890
Gabor Szabo: And everyone, thanks everyone who were watching, on YouTube, and, please,

441
00:51:45.800 --> 00:51:57.760
Gabor Szabo: like the video and follow the channel, definitely. But also, I would like to remind you that below the video, you will find information about this event, like links and stuff like this.

442
00:51:58.140 --> 00:52:14.480
Gabor Szabo: and also a link to the future events. And in the future events, if you join, then you will have the opportunity to have a conversation and ask the presenter, so I think it's more fun than just watching the video.

443
00:52:15.310 --> 00:52:27.310
Gabor Szabo: So that's it. Thank you again, Kirill, and I hope to see everyone else, everyone again at a later video. Thank you, and bye-bye.

