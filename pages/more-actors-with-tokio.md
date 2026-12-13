---
title: More actors with Tokio
timestamp: 2026-11-18T18:30:01
author:
published: true
show_related: true
description:
tags:
---

Does `Arc<Mutex<T>>` make you feel uncomfortable too?

In an async world, we can happily use Tokio to write applications which communicate. Apart from the basics, and unbeknownst to many, Tokio gives us all the primitives we need to structure our apps in a maintainable, testable, and reusable way: the actor model.
But there are many ways to implement actors, and some lack good testability, require magic, or constrain the user needlessly. Additionally, actors are only one side of the story! The others are channels and future combinators.

## Speaker

[Rafael Bachmann](https://www.linkedin.com/in/barafael/) Developer and educator

I'm a Rust coder based in Germany. Grew up in Greece, tried to become a musician, didn't, started coding.
Tried to become a C/C++ embedded developer, didn't, learned Rust.
The rest is my career.

The [blog of Rafael Bachmann](https://barafael.github.io/).

## Links

* [Rafael Bachmann](https://www.linkedin.com/in/barafael/)
* [Blog of Rafael Bachmann](https://barafael.github.io/)
* [GitHub of Rafael Bachmann](https://github.com/barafael) The slides are there!
* [The AI Founder Community](https://ai.lounge.ai/)
* [Rustaahholics](https://facebook.com/groups/rustaholics)
* [Rust on Telegram](https://rust.code-maven.com/telegram)
* [Actors with Tokio](https://ryhl.io/blog/actors-with-tokio/) by Alice Ryhl
* [If you use Tokio, you should override the default allocator](https://dial9-rs.github.io/blog/allocator-contention-in-a-tokio-service/)
* [Load-Bearing Oneliners in the Rust Standard Library](https://barafael.github.io/posts/load-bearing-oneliners-in-the-rust-standard-library/)
* [Markdown Presentation Ecosystem](https://marp.app/)
* [The Embedded Rustacean](https://www.theembeddedrustacean.com/)
* [Andrew Gauger- Rust GUI frameworks](https://andygauge.github.io/rust-gui-frameworks/)
* [Rust GUI frameworks GitHub](https://github.com/andygauge/rust-gui-frameworks)
* [A Critique of GPUI](https://blog.zortax.de/posts/a-critique-of-gpui)
* [slint - GUIs for Embedded, Desktop, and Mobile](https://slint.dev/)
* [Atomic Design](https://atomicdesign.bradfrost.com/table-of-contents/) - Source for Frontend

{% youtube id="8yyt0HkpNJk" file="2026-12-10-More-actors-with-Tokio-by-Rafael-Bachmann.mp4" %}

## Timestamp

* 00:00 Introduction by Gabor Szabo
* 01:50 Introduction by Rafael Bachmann
* 04:07 About the presentation - autonomous agents?
* 06:00 About the subtitle.
* 06:20 Alan Kay on OOP
* 08:57 Communicating Applications - What is Communication?
* 10:08 We expect our systems to be...
* 13:02 mpsc (Multiple-Producer Single-Consumer)
* 16:30 Demonstration of 2 senders, 1 receiver and a queue
* 19:09 Questions? No questions received.
* 19:20 Tokio Oneshot channel
* 20:50 select!
* 22:57 Actors by example (with select!)
* 25:40 Questions? No questions received.
* 25:52 The watchdog
* 27:31 Pipeline to download pages and process them.
* 30:57 Graceful shutdown
* 31:30 The Pattern: An actor is its data
* 32:59 Messages own their data
* 33:50 The event loop is a consuming method
* 36:00 Q: Does it work like Queue in Buffer?
* 36:32 Q: Just curious about does it allocate heap or Stack?
* 37:42 Q: What happens if there is a power failure? Will the system have to redo the same jobs that were already partially done?
* 41:15 Q: Do we need `#[async_trait]` for this?
* 42:00 Leave the spawning to the user
* 43:22 No actor handles
* 44:57 Testing with spawning and sleeping (BAD)
* 47:00 Testing without spawning and sleeping (GOOD)
* 48:59 Architecture: Good stuff
* 49:23 Costs
* 52:46 Alleviate
* 54:38 Natural shutdown
* 55:18 Beyond mpsc (mpmc, broadcast, watch, embassy PubSubChannel)
* 58:47 The only thing better than an actor
* 59:22 There is no Rust actor framework
* 1:02:45 Q: what does self.handle(msg); look like?
* 1:05:40 Q: does self.handle(msg); need to be async?
* 1:06:27 Q: Can we make an actor framework with `#[async_trait]`?
* 1:06:40 Q: What do you think on the Atomic Design Principle (As it is used in Frontend), where Atom -> Molecules -> Organisms are assembled from the scratch by deduplicating and Reusing them. How this can be use for the Backend Design Principle as per your experience? OR Combine Actor Design with Atomic Principle...
* 1:09:00 There is no Rust actor framework
* 1:09:10 Alan Kay in 1997
* 1:09:48 Alan Kay in 2003
* 1:11:15 Thanks
* Do you think Tokio default allocator is bad for Actors?
* What are your opinion on Cargo fmt, Cargo Proptet, Cargo Mutants?



## Transcript

1
00:00:01.870 --> 00:00:19.159
Gabor Szabo: So, hi, and welcome to this event, to this new event of the Code Maven YouTube channel, and specifically the Rust Maven events. My name is Gabor Szabo, I'm organizing these, I'm providing training and consulting services to companies.

2
00:00:19.160 --> 00:00:22.320
Gabor Szabo: And I think it's really important to

3
00:00:22.320 --> 00:00:34.310
Gabor Szabo: to share knowledge in an international fashion, so that's why we have these events. Rafael, I would really like to thank you for agreeing to give this presentation.

4
00:00:34.590 --> 00:00:49.889
Gabor Szabo: I have to think about always focusing on the camera, not on the screen. Good. So thank you, thank you very much. And, thanks everyone who joined us at this event in sort of in person, online, but in person, really.

5
00:00:51.220 --> 00:01:07.600
Gabor Szabo: And thank you very much for everyone who is watching it on YouTube, and if you do that, then first of all, start by liking the video and following the channel, and then note that below the video, you will find a link to both the future events, so you can look at them and register to other events.

6
00:01:07.650 --> 00:01:26.530
Gabor Szabo: and also to various notes about these events, this event specifically, links and information about Rafael, the speaker, and so on. You… I just want to remind everyone who is here that you have the privilege of asking questions in the chat room, so feel free to do that.

7
00:01:27.200 --> 00:01:41.059
Gabor Szabo: And I think that's it. Yeah, one more note, after the presentation, after the… and after we stop the recording, whoever is here, you can stay on, and we can continue chatting. That's another…

8
00:01:41.060 --> 00:01:48.770
Gabor Szabo: a nice thing about actually being present at the live event. So, thank you very much, Rafael, again, and the stage is yours.

9
00:01:50.590 --> 00:02:05.769
Rafael Bachmann: Thank you, Gabor, very much also for the opportunity to do this here. We are actually all very lucky today. Me, because I did this presentation in the Rust Lab in Italy a month ago, but it was not recorded.

10
00:02:05.770 --> 00:02:13.310
Rafael Bachmann: And today it is recorded, and you, because you weren't there, and now you get the presentation anyway, So

11
00:02:13.400 --> 00:02:22.540
Rafael Bachmann: First, a bit about me. I'm Rafael. I am based in Germany, in the center of Germany, in the city called Furt, close to Nuremberg.

12
00:02:22.600 --> 00:02:33.679
Rafael Bachmann: And, my career has been just software development, starting out with C and C++ on bare metal embedded targets, little microcontrollers.

13
00:02:33.680 --> 00:02:51.759
Rafael Bachmann: Then moved on, and in order to be able to do Rust, I moved on to the automotive industry for a while. And now, for three and a half, three and some years, I have been in the network monitoring industry, also in a company close to… based close to Nuremberg.

14
00:02:52.050 --> 00:03:02.379
Rafael Bachmann: And there, the… you can already guess the topic that was tying all these jobs together was communication of technical systems.

15
00:03:02.960 --> 00:03:21.720
Rafael Bachmann: Communication of humans goes without saying, but also the technical systems that we were building, the main focus, really, and the main challenge and the difficulty, and also the utility of the systems we were building, was that these systems have to communicate with other systems and not get too confused while doing so.

16
00:03:23.700 --> 00:03:32.550
Rafael Bachmann: I also organized the Rust Nuremberg meetup, which used to be an online meetup during COVID, and then stayed that way.

17
00:03:32.720 --> 00:03:41.679
Rafael Bachmann: Nowadays, the community of My Little Nuremberg meetup has kind of flocked towards the Berlin Hack and Learn, and I've stopped doing online events.

18
00:03:41.720 --> 00:04:04.920
Rafael Bachmann: But I'm open to doing specific, focused sessions like this one here, because we used to be a very informal group with no presentations. Maybe in order to do presentations, we can have, like, targeted events once every two or three months, so I'll keep you posted on the links I will share if you are interested. We have a bunch of people lined up that might be interesting speakers.

19
00:04:06.030 --> 00:04:18.700
Rafael Bachmann: As for today, this presentation is titled, More Actors with Tokyo, and that is a reference to the inspiration of it, which was a blog post by Alice Rule.

20
00:04:18.990 --> 00:04:33.919
Rafael Bachmann: She's a Danish Rust developer, and employee of Google, and maintainer of Tokyo. And a few years ago, actually 2021, I think, she posted a blog called Actors with Tokyo.

21
00:04:34.260 --> 00:04:49.929
Rafael Bachmann: And there, she laid out kind of the bare minimum of what actors would look like when you were using Tokyo to do it. No extra libraries, just Tokyo, and the main idea being kind of having

22
00:04:50.080 --> 00:04:53.420
Rafael Bachmann: Not agents in the current sense of the word, but, like.

23
00:04:53.790 --> 00:04:58.640
Rafael Bachmann: Autonomous entities that communicate with each other using messages.

24
00:04:58.650 --> 00:05:13.229
Rafael Bachmann: and that they have kind of protected state inside them, the only way to change that state being a message. And then I picked up this pattern, this was when I was in automotive, and a colleague showed it to me, because I was being so unstructured.

25
00:05:13.230 --> 00:05:24.670
Rafael Bachmann: And this blog post really made it much easier, and then over the years, the patterns from the blog post, I started evolving them, and I've arrived at a new, what I feel like is a new milestone.

26
00:05:24.770 --> 00:05:40.250
Rafael Bachmann: And this is why I call it More Actors with Tokyo. I've talked with Alice a little bit, and she agrees with the ideas, she gave me some new inputs. Really, the point is, and I also make this point in my own blog post about the subject, if you're gonna read just one.

27
00:05:40.480 --> 00:05:54.920
Rafael Bachmann: post, read hers, because it's the fundamental idea, and we're just building a little bit on rephrasing parts of it, but really it's the same idea, and the credit belongs all to her, also because she basically did half of Tokyo.

28
00:05:55.240 --> 00:05:59.179
Rafael Bachmann: And actually, almost everything of Tokyo documentation.

29
00:06:00.810 --> 00:06:19.100
Rafael Bachmann: The subtitle is How to Not ArcMuteXT, and that's kind of an inside joke. If you've used any agent for Rust async work, you'll have seen ArcMuteXT. Also, as a human, we used to do this a lot, and there are reasons to not do it, and we'll get into that.

30
00:06:19.860 --> 00:06:29.799
Rafael Bachmann: But first, let's take a little detour on Alan Kay, who is probably known to you as, among many other things, the…

31
00:06:29.940 --> 00:06:35.309
Rafael Bachmann: Person that coined the phrase object-oriented programming, back then with small talk.

32
00:06:36.810 --> 00:06:50.070
Rafael Bachmann: And years after making small talk, he actually said, I'm sorry that I long ago coined the term objects for this topic, because it gets many people to focus on the lesser idea. The big idea is messaging.

33
00:06:51.200 --> 00:06:54.730
Rafael Bachmann: So nowadays, when you see a traditional Java codebase.

34
00:06:54.960 --> 00:07:05.450
Rafael Bachmann: you see classes, you see inheritance, you see maybe methods and overloading and polymorphism, these things. That's what OOP means nowadays, I guess.

35
00:07:06.120 --> 00:07:22.210
Rafael Bachmann: Meanwhile, Alan K says the big idea is messaging, and OOP models this because a method call on a instance of a class, that is an object, a method call on an object is kind of like sending a message, because we're giving some data to the thing.

36
00:07:22.700 --> 00:07:26.719
Rafael Bachmann: Yeah, but it's at least traditionally all synchronous.

37
00:07:27.320 --> 00:07:35.429
Rafael Bachmann: So we call a function, and then when the function is terminated, we have done it, but if the function takes a while to do, we are blocked.

38
00:07:35.990 --> 00:07:41.390
Rafael Bachmann: And messaging is different. Messaging means we send a thing, And that's it.

39
00:07:42.180 --> 00:07:49.849
Rafael Bachmann: Maybe we send a thing that lets us also reply, we'll get into that, but even then, in the meantime, we can still proceed with useful work.

40
00:07:50.760 --> 00:07:58.049
Rafael Bachmann: And we are not coupling our own time to the time of some other instance.

41
00:08:00.480 --> 00:08:18.819
Rafael Bachmann: he became clearer, LNK became clearer in 2003, when he said, OOP to me means only messaging, local retention and protection and hiding of state process. So, messaging, we discussed, local retention, that's kind of encapsulation, and protection, and hiding of state… that's all about encapsulation.

42
00:08:18.820 --> 00:08:21.439
Rafael Bachmann: State process is mutation.

43
00:08:21.860 --> 00:08:31.259
Rafael Bachmann: in Rust terms, an extreme late binding of all things. We will see later, channels is a great answer to that, what that means.

44
00:08:31.860 --> 00:08:52.379
Rafael Bachmann: can be done in small talk and in Lisp, he said. There are possibly other systems in which this is possible, but I'm not aware of them. Three years later, the great, Graydon Hoare would write Rust. Back then, it was also very different, and then another 20 years later, we are here, and we have async in Rust, and we have Tokyo, and I will show you how to

45
00:08:52.510 --> 00:08:54.459
Rafael Bachmann: Translate these ideas.

46
00:08:54.750 --> 00:08:56.860
Rafael Bachmann: to… to Rust and Tokyo.

47
00:08:57.120 --> 00:09:01.990
Rafael Bachmann: But first, why are we doing this? Well, we want our…

48
00:09:02.180 --> 00:09:05.689
Rafael Bachmann: Applications that we write to be able to communicate.

49
00:09:06.530 --> 00:09:19.610
Rafael Bachmann: Unless we're just doing a kind of math kernel, but anything that will go on the network or be in a kind of closed network, such as a car or a spaceship, there's always communication involved.

50
00:09:20.630 --> 00:09:31.209
Rafael Bachmann: But communication is a really hairy beast. It's super unreliable, and it's strange, and it's always, almost always asynchronous. The communication is kind of…

51
00:09:31.480 --> 00:09:36.069
Rafael Bachmann: Trusting the outside world to behave in a certain…

52
00:09:36.320 --> 00:09:52.420
Rafael Bachmann: deterministic manner, and, like, that already sounds like an unreasonable expectation. Like, if I weave, wave, I expect the other person to wave, and then after this, we… we never know what is actually… what's actually going on.

53
00:09:52.970 --> 00:09:54.700
Rafael Bachmann: There's something in the chat?

54
00:09:56.860 --> 00:10:00.690
Rafael Bachmann: Thanks for sharing the original link, that's, that's perfect.

55
00:10:00.880 --> 00:10:05.369
Rafael Bachmann: Yeah, so, communication being so unreliable and so strange.

56
00:10:05.690 --> 00:10:16.530
Rafael Bachmann: we make technical systems communicate, and we want them to be open to talk, to have a system boundary. This could be rest, this could be anything else. Let's see, something is communicating…

57
00:10:17.400 --> 00:10:18.920
Rafael Bachmann: Okay.

58
00:10:19.540 --> 00:10:23.130
Rafael Bachmann: I just get some, some bings from, from, from, from Zoom.

59
00:10:23.820 --> 00:10:25.459
Rafael Bachmann: But I just ignore them.

60
00:10:26.390 --> 00:10:50.819
Rafael Bachmann: Okay, so not only do we want our systems to be open to talk on the system boundary, we want them to be also closed to modification. We don't want to have any side channel or, like, unintentional, maybe malicious direct communication that then achieves something that we maybe didn't want. We want to protect the state of our system, such as a database, from nefarious outside communication.

61
00:10:51.490 --> 00:10:57.990
Rafael Bachmann: This can include also communicating very quickly, and then the system falls over. That's another thing we want to hide.

62
00:10:58.510 --> 00:11:14.119
Rafael Bachmann: We want to be resilient against internal and external nonsense. So, if somebody sends us invalid data, we want to be graceful about it. And also, if we ourselves have an internal crash, we need this to be

63
00:11:14.120 --> 00:11:19.119
Rafael Bachmann: Basically, a matter of just restarting some system, and then we'll be fine.

64
00:11:19.960 --> 00:11:23.050
Rafael Bachmann: To summarize, we want to fail sanely.

65
00:11:23.250 --> 00:11:42.879
Rafael Bachmann: And when we are asked to quit, and when a system is asked to shut down, maybe in a case of a firmware update, or just the system is being shut down to save energy, then we want to be able to finish our business, whatever it is, and then leave cleanly, like, leaving without any crashes, leaving gracefully.

66
00:11:43.960 --> 00:12:02.049
Rafael Bachmann: This is hard, because we can see that the real-world systems that try this always have problems with this. An arc mutex of a resource, okay, that is clearly not the answer. The arc, if you don't know, allows you to, share ownership of something.

67
00:12:02.530 --> 00:12:10.640
Rafael Bachmann: But it doesn't allow you to mutate. So you can share ownership dynamically, not as, like, Rust normally does statically, but dynamically.

68
00:12:10.830 --> 00:12:27.249
Rafael Bachmann: for example, between many users of some kind of service. The mutex, then, does allow you to mutate what it contains, but only one at a time. And the resource is the actual thing we want to get to. And this is kind of a data structure, and it works

69
00:12:27.500 --> 00:12:28.860
Rafael Bachmann: People do it.

70
00:12:29.090 --> 00:12:38.079
Rafael Bachmann: Also, the C world, C++ world is full of this pattern, also Python. In Python, actually, everything is this, kind of different, but yeah, similar thing.

71
00:12:38.800 --> 00:12:41.540
Rafael Bachmann: We want to explore a different way to doing this.

72
00:12:41.730 --> 00:13:01.569
Rafael Bachmann: Which is that we want to dedicate tasks, not threads, but tasks, to different purposes, and we want to connect them by channels. So if we have a purpose of a system, there should be a task that is responsible for that purpose, and if somebody else wants to talk to it, they should use a channel.

73
00:13:03.050 --> 00:13:04.530
Rafael Bachmann: Now, what's a channel?

74
00:13:04.920 --> 00:13:08.180
Rafael Bachmann: Let's explore the most important one first.

75
00:13:08.300 --> 00:13:25.200
Rafael Bachmann: But before this, I need to make a small preface. This is titled, More Actors with Tokyo Actors, and actors in different programming languages mean something very specific. It means there's an inbox, and anybody can send to that inbox once they know

76
00:13:25.230 --> 00:13:33.530
Rafael Bachmann: the address. No channels in that design. In Rust, it makes more sense to have dedicated channels to talk in the dynamic topology.

77
00:13:33.580 --> 00:13:50.460
Rafael Bachmann: And I call it actors, it's also very related to the idea, if you are very academic and very strict on the idea of actors, I invite you to just temporarily broaden your mind to see it this way. But this has not, like, this has not led to any arguments, I promise.

78
00:13:50.960 --> 00:13:52.960
Rafael Bachmann: Okay, so MPSC Channel…

79
00:13:53.520 --> 00:14:05.000
Rafael Bachmann: is how we make a collector-style topology. It means we have maybe many places where data is created, such as a monitoring system.

80
00:14:05.170 --> 00:14:13.720
Rafael Bachmann: But they are all supposed to go to a central point, like a collector style, like a… maybe a chat room where everybody sends the messages inside.

81
00:14:13.850 --> 00:14:15.219
Rafael Bachmann: Into the chat room.

82
00:14:16.140 --> 00:14:28.320
Rafael Bachmann: There's a bounded buffer. This makes sense, to bound your buffers. This means that only, let's say, 16 messages or 124 messages can be in flight at the same time.

83
00:14:28.610 --> 00:14:36.120
Rafael Bachmann: And whoever is taking the messages out of the collection point Has to, of course,

84
00:14:36.530 --> 00:14:40.719
Rafael Bachmann: Take them out until there's none in there anymore, but…

85
00:14:40.910 --> 00:14:44.509
Rafael Bachmann: There's a special situation where the buffer is full.

86
00:14:45.110 --> 00:14:48.760
Rafael Bachmann: If there's 124 messages in it, and no more fit.

87
00:14:49.130 --> 00:14:56.320
Rafael Bachmann: This situation is called back pressure, because what happens next is that every sender, and there can be many senders.

88
00:14:56.440 --> 00:14:59.280
Rafael Bachmann: It's then stopped when they try to send.

89
00:15:00.010 --> 00:15:07.449
Rafael Bachmann: Logically, because there's no more space in the buffer. It's an obvious thing to do, but this is kind of beautiful, because that means they will stop processing.

90
00:15:07.640 --> 00:15:10.970
Rafael Bachmann: And maybe that means that they're…

91
00:15:11.210 --> 00:15:19.470
Rafael Bachmann: previous stage is then eventually also stopped. So the system kind of elastically comes to a halt, Until…

92
00:15:19.990 --> 00:15:24.900
Rafael Bachmann: The space becomes available again, and then the whole train starts moving again.

93
00:15:25.260 --> 00:15:31.419
Rafael Bachmann: Imagine doing this with an ArcMutex resource. You eventually end up building a channel anyway.

94
00:15:32.210 --> 00:15:36.020
Rafael Bachmann: And then there's another crucial detail for what I'll show later.

95
00:15:36.850 --> 00:15:46.850
Rafael Bachmann: Multiple producer means there can be many senders, but when every sender has dynamically gone away, because maybe their task has ended.

96
00:15:47.160 --> 00:15:51.029
Rafael Bachmann: Then receiving on such a channel returns none.

97
00:15:52.630 --> 00:15:58.850
Rafael Bachmann: And the crucial point here is that you get more senders by cloning a sender.

98
00:15:58.960 --> 00:16:01.260
Rafael Bachmann: just the normal clone trait from Rust.

99
00:16:01.970 --> 00:16:06.770
Rafael Bachmann: If you have no more senders, then no sender can ever be created again.

100
00:16:07.640 --> 00:16:11.740
Rafael Bachmann: So, if you hold a receiver, and you receive on it.

101
00:16:12.100 --> 00:16:14.450
Rafael Bachmann: You await it, and it returns you none.

102
00:16:14.730 --> 00:16:18.399
Rafael Bachmann: This means nobody can ever send you a message again.

103
00:16:18.890 --> 00:16:20.550
Rafael Bachmann: And at that point, what…

104
00:16:20.950 --> 00:16:26.849
Rafael Bachmann: It's the same way of dealing with such situation, is to also cleanly shut down.

105
00:16:27.500 --> 00:16:34.490
Rafael Bachmann: Normally, we will see an example of this. But first, let's play with this. We have a sender here, one sender.

106
00:16:34.820 --> 00:16:51.209
Rafael Bachmann: Let's, clone… actually, no, that's the receiver, I'm sorry. It just says sender here, which made me confused. This is the receiver, and it says that it has one sender right now. Let's take this TX, which is the actual sender, and clone it. Now we have two.

107
00:16:51.730 --> 00:17:00.209
Rafael Bachmann: Actually, let's drop it again. We can clone it again. Now we have two senders. And I will send, letter A along the channel.

108
00:17:00.590 --> 00:17:04.129
Rafael Bachmann: And now we see, in the buffer of the receiver, there is an A.

109
00:17:04.310 --> 00:17:05.520
Rafael Bachmann: And it's blue.

110
00:17:06.410 --> 00:17:08.789
Rafael Bachmann: And I'll send a red bee as well.

111
00:17:09.740 --> 00:17:11.069
Rafael Bachmann: and A1.

112
00:17:12.050 --> 00:17:13.839
Rafael Bachmann: and A2.

113
00:17:15.680 --> 00:17:17.570
Rafael Bachmann: Now the buffer is almost full.

114
00:17:18.290 --> 00:17:19.980
Rafael Bachmann: Let's say we know…

115
00:17:20.430 --> 00:17:26.799
Rafael Bachmann: As the actor that holds the receiver, hit the receive, we get an A, and the buffer gets shorter by 1.

116
00:17:27.349 --> 00:17:29.820
Rafael Bachmann: The fill ratio is 3 of 5.

117
00:17:31.430 --> 00:17:35.440
Rafael Bachmann: Then we send another 5 from the TX0.

118
00:17:36.600 --> 00:17:38.900
Rafael Bachmann: And we send a 6.

119
00:17:39.240 --> 00:17:41.770
Rafael Bachmann: from the TX2. Now the buffer is full.

120
00:17:42.210 --> 00:17:43.310
Rafael Bachmann: That's okay.

121
00:17:43.730 --> 00:17:52.890
Rafael Bachmann: No problem yet, but let's see what happens if we send a 9 from the TX0. The 9 is held in the sender.

122
00:17:54.690 --> 00:17:59.000
Rafael Bachmann: And I can no longer send anything. In fact, I'm blocked.

123
00:17:59.360 --> 00:18:10.750
Rafael Bachmann: on the sending. Blocked in the future sense. I don't need to necessarily completely block everything, but in this case, we are. And the same goes if I send a 0 on the TX1.

124
00:18:11.760 --> 00:18:15.980
Rafael Bachmann: They are not in the buffer, because the buffer is full, but let's empty the buffer.

125
00:18:16.140 --> 00:18:20.119
Rafael Bachmann: I hit receive, and I got a B. This was the second thing we sent.

126
00:18:20.440 --> 00:18:25.759
Rafael Bachmann: And at the same time, the 9 was then placed in the end of the buffer.

127
00:18:25.930 --> 00:18:27.810
Rafael Bachmann: And the TX0 got unblocked.

128
00:18:28.350 --> 00:18:29.650
Rafael Bachmann: And I receive again.

129
00:18:30.300 --> 00:18:37.260
Rafael Bachmann: And the TX2 got unblocked, the 0 was pushed to the end of the buffer, and we received A1. This is…

130
00:18:37.370 --> 00:18:45.939
Rafael Bachmann: everything you need to know, kind of. There's more, but the important part you need to know about the MPC. Let's drop the senders, let's see what happens.

131
00:18:47.220 --> 00:18:48.100
Rafael Bachmann: Okay.

132
00:18:48.840 --> 00:18:52.439
Rafael Bachmann: Now, we can empty the buffer still, because there's still data.

133
00:18:54.210 --> 00:18:59.159
Rafael Bachmann: And now there's none, and the receiver becomes also invalid.

134
00:18:59.510 --> 00:19:05.999
Rafael Bachmann: every center is gone and nothing can arrive. Questions about the MPC? Just speak, because I can't see…

135
00:19:06.590 --> 00:19:07.550
Rafael Bachmann: From here.

136
00:19:13.550 --> 00:19:14.400
Rafael Bachmann: No questions?

137
00:19:14.400 --> 00:19:17.039
Gabor Szabo: I don't see any questions, I don't see any questions.

138
00:19:17.040 --> 00:19:18.949
Rafael Bachmann: Great, then let's proceed.

139
00:19:20.640 --> 00:19:30.999
Rafael Bachmann: There's another channel, it's called the OneShot. No worries, because it's easier than the MPC, actually much easier. It's just a prerequisite for the next thing we need to know.

140
00:19:31.500 --> 00:19:41.049
Rafael Bachmann: So, let's create the one-shot. OneShot, as the name implies, is kind of applied asynchronous ownership in Rust. We have a sender and a receiver, only one of each.

141
00:19:42.350 --> 00:19:46.540
Rafael Bachmann: And the sender, when you send on it, gets consumed.

142
00:19:47.710 --> 00:19:53.939
Rafael Bachmann: At this point, what we sent is in the channel, and the center handle is dropped.

143
00:19:54.340 --> 00:19:59.379
Rafael Bachmann: And then when we await the receiver, We get what was…

144
00:19:59.690 --> 00:20:05.329
Rafael Bachmann: sent, and also the receiver was consumed. Can only be hap… can only be done once.

145
00:20:06.160 --> 00:20:13.480
Rafael Bachmann: If you await before anybody has sent, that simply blocks. You can drop that future, and then it's gone.

146
00:20:13.700 --> 00:20:20.060
Rafael Bachmann: Or, you can await, And then you can send that letter again. I'll send a 5 this time.

147
00:20:21.900 --> 00:20:24.169
Rafael Bachmann: And once you send it, it yields.

148
00:20:24.630 --> 00:20:30.489
Rafael Bachmann: Or, you can drop the TX, Which makes the channel closed.

149
00:20:31.240 --> 00:20:38.200
Rafael Bachmann: The receiver doesn't know it yet, because it hasn't awaited, but the moment it awaits, you get an error notifying you that nothing

150
00:20:38.530 --> 00:20:39.760
Rafael Bachmann: was ever sent.

151
00:20:41.200 --> 00:20:45.780
Rafael Bachmann: Here, by the way, you can see always the history of what happens?

152
00:20:46.310 --> 00:20:49.050
Rafael Bachmann: Why would you want to use that?

153
00:20:49.750 --> 00:20:52.479
Rafael Bachmann: Well… We will see in a second.

154
00:20:53.320 --> 00:20:56.130
Rafael Bachmann: The next prerequisite is the select micro.

155
00:20:56.470 --> 00:21:03.290
Rafael Bachmann: It is maybe the most powerful, but also the most dangerous macro inside Tokyo. Not just maybe, actually, definitely it is.

156
00:21:04.000 --> 00:21:07.229
Rafael Bachmann: Future, select is a futures combinator.

157
00:21:07.420 --> 00:21:19.610
Rafael Bachmann: means you put different futures in it, and they are pulled in a certain way. In this case, the select macro, it pulls all the mid parts.

158
00:21:19.810 --> 00:21:26.370
Rafael Bachmann: So in this case, receiving on an MPSC receiver, and waiting for a timeout to happen.

159
00:21:27.260 --> 00:21:30.719
Rafael Bachmann: And whichever happens first, whichever yields

160
00:21:31.180 --> 00:21:37.139
Rafael Bachmann: Becomes ready first, then gets to have a winner branch.

161
00:21:37.580 --> 00:21:39.740
Rafael Bachmann: And then gets to execute some code.

162
00:21:40.100 --> 00:21:43.159
Rafael Bachmann: So, imagine you're waiting on 7 different things.

163
00:21:43.350 --> 00:21:48.709
Rafael Bachmann: And you're racing them all, they're all doing something, and once one wins, the others are dropped.

164
00:21:49.200 --> 00:21:50.470
Rafael Bachmann: They're canceled.

165
00:21:51.120 --> 00:21:53.660
Rafael Bachmann: And the remaining one gets to run some code.

166
00:21:53.910 --> 00:21:59.629
Rafael Bachmann: There's only one winner, and this has a very nice consequence. It means that you can use

167
00:21:59.770 --> 00:22:04.749
Rafael Bachmann: Local variables, In each of the winner arms.

168
00:22:05.270 --> 00:22:08.849
Rafael Bachmann: Yeah, because the, you know, local variables…

169
00:22:08.900 --> 00:22:18.069
Rafael Bachmann: cannot be… it's not possible for us to, like, have concurrent access to a variable, but this isn't concurrent access, because the winner branch is only one.

170
00:22:18.070 --> 00:22:35.019
Rafael Bachmann: But this would be very difficult if you would express it with tasks, with Tokyo tasks, which are freestanding things. They cannot, obviously cannot refer to local variables. You could emulate this kind of behavior with tasks only if you didn't use local variables.

171
00:22:35.090 --> 00:22:42.720
Rafael Bachmann: So this is a very useful primitive. I've heard it described and makes a lot of sense, as a single-thread concurrency primitive.

172
00:22:43.120 --> 00:22:54.180
Rafael Bachmann: Because these arms, these mid parts of the arms, do run concurrently. Every one is pulled fairly until one wins.

173
00:22:57.060 --> 00:23:03.450
Rafael Bachmann: Okay, let's have a few examples, and here we see an example of the MPSC used together with the one-shot.

174
00:23:03.880 --> 00:23:23.859
Rafael Bachmann: This is a watchdog. Maybe if you do embedded, you know what a watchdog does. It's a thing you need to feed or pet at a certain rate, and if you don't, it bites. And you can use this in a system, for example, if you want to have a client send you a message every 2 seconds, just to prove that they're still there.

175
00:23:24.100 --> 00:23:26.280
Rafael Bachmann: And once this message doesn't come in.

176
00:23:26.740 --> 00:23:44.909
Rafael Bachmann: you are no longer petting the watchdog, and then it bites. And then you can, for example, reset the system. Or in embedded, it's frequently used if you have some kind of loop. If the loop gets stuck somewhere and you need a real-time property in your system, the watchdog, which is actually hardware, will just reset your chip and start everything afresh.

177
00:23:45.340 --> 00:23:48.059
Rafael Bachmann: But in our sense, it's more to…

178
00:23:48.250 --> 00:24:07.240
Rafael Bachmann: supervise remote communication, like a ping interval, or let's say we want activity from a page within 10 minutes, and if the activity doesn't come in, then we want to log out the user in an online banking kind of application, this kind of thing.

179
00:24:08.470 --> 00:24:10.309
Rafael Bachmann: So, let's spawn the thing.

180
00:24:10.550 --> 00:24:22.770
Rafael Bachmann: And you can already see the timer decreasing, and I'm not gonna do anything. Oh, huh? So, when this happened, you saw an expired message going on the one-shot receiver here. Let's do that again, because it might have been a bit quick.

181
00:24:23.090 --> 00:24:27.350
Rafael Bachmann: The timer decreases. This is a select. You can see that's a select.

182
00:24:28.090 --> 00:24:35.859
Rafael Bachmann: And the select races… both the timer and receiving of the reset message. And when the timer

183
00:24:36.010 --> 00:24:41.499
Rafael Bachmann: expires, the arm here of the select wins, and sends the message.

184
00:24:43.830 --> 00:24:49.989
Rafael Bachmann: Let's this time send a reset before the expiry, and you can see that resetting the timer.

185
00:24:50.360 --> 00:24:54.540
Rafael Bachmann: So we are kind of modifying the local variable of the timer state.

186
00:24:54.930 --> 00:24:57.649
Rafael Bachmann: From the other arm of the select.

187
00:24:57.860 --> 00:24:59.110
Rafael Bachmann: Which is neat.

188
00:24:59.690 --> 00:25:01.940
Rafael Bachmann: And we can also stop.

189
00:25:02.840 --> 00:25:05.289
Rafael Bachmann: And then we can drop the reset.

190
00:25:06.130 --> 00:25:12.729
Rafael Bachmann: And that will be noticed on the one-shot, because we have dropped the sender, it will have a receive error.

191
00:25:13.980 --> 00:25:20.390
Rafael Bachmann: And this is a completely normal pattern. With this, you would then know, aha, the watchdog has exited in a different way.

192
00:25:22.770 --> 00:25:34.349
Rafael Bachmann: So we have a one MPSC, which we learned about here. We have a select in the middle with receiving on the MPSC and sleeping, and we have a one-shot. This kind of subsumes

193
00:25:34.860 --> 00:25:40.269
Rafael Bachmann: Every prerequisite in basically a simple actor that we have.

194
00:25:40.420 --> 00:25:43.270
Rafael Bachmann: Questions for this one, because it is kind of intricate.

195
00:25:48.290 --> 00:25:50.260
Rafael Bachmann: Or in general, so far.

196
00:25:52.240 --> 00:25:54.060
Rafael Bachmann: Cool, so we can proceed.

197
00:25:55.780 --> 00:26:07.769
Rafael Bachmann: This is the code for the watchdog, in case you were wondering, but I will not go through it in great detail, because there are some intricate stuff, namely this pin here, which mainly just enables us to

198
00:26:07.920 --> 00:26:13.170
Rafael Bachmann: To pin… to pull a mutable reference to the sleep.

199
00:26:13.860 --> 00:26:29.170
Rafael Bachmann: But here you have simply the select and the two arms of the select, which are racing against each other. And you can see here that the sleep, which is a local variable, is mutated and reset it to the current time.

200
00:26:29.570 --> 00:26:31.229
Rafael Bachmann: Plus the duration.

201
00:26:31.480 --> 00:26:37.389
Rafael Bachmann: once the signal of a reset comes in. This is the entire code of the whole thing. And this is airtight.

202
00:26:38.850 --> 00:26:40.570
Rafael Bachmann: Maybe…

203
00:26:40.900 --> 00:26:47.459
Rafael Bachmann: What there's one thing that I wanted to mention here, which is that a Tokyo Select usually

204
00:26:47.670 --> 00:26:49.029
Rafael Bachmann: We'll be in a loop.

205
00:26:49.300 --> 00:26:56.309
Rafael Bachmann: Because that enables you To do the race, and then once somebody has won, do the race again.

206
00:26:56.950 --> 00:26:58.860
Rafael Bachmann: Until you hit a break.

207
00:26:59.130 --> 00:27:06.930
Rafael Bachmann: And the natural breaking point here is that the reset MPSC channel, returns a none.

208
00:27:07.750 --> 00:27:10.979
Rafael Bachmann: And once it does so, we simply break.

209
00:27:11.110 --> 00:27:16.599
Rafael Bachmann: And we learned before that this is the case when nobody ever can send us a message again and the buffer is empty.

210
00:27:17.700 --> 00:27:20.560
Rafael Bachmann: In which case, we know that we can exit this loop.

211
00:27:20.730 --> 00:27:30.070
Rafael Bachmann: And at this point, the expiry TX will be dropped, so everybody who's watching, the person that's watching the watchdog, will also get notified that the watchdog's gone.

212
00:27:31.760 --> 00:27:35.509
Rafael Bachmann: Let's look at a more intricate design. We have a pipeline.

213
00:27:35.640 --> 00:27:55.439
Rafael Bachmann: of resources, and we have a reader that reads from a text file, a downloader, which takes these URLs that come in as messages and concurrently downloads them. Then we have a processor, which is taking the HTML that was downloaded, presumably, and extracting, let's say, the title.

214
00:27:56.690 --> 00:28:03.610
Rafael Bachmann: And in the end, the results are collected. This is actually a realistic example, it lives on my GitHub as the actual code.

215
00:28:04.750 --> 00:28:16.400
Rafael Bachmann: The main part here that is complicated is the futures unordered. It's simply a collection of futures that, can be pulled at the same time, and once one…

216
00:28:16.760 --> 00:28:30.099
Rafael Bachmann: becomes ready, it's taken out of the futures unordered, and another one can go in. Like, we have bounded number of futures in our futures unordered. So in this case, let's send some messages from here.

217
00:28:30.760 --> 00:28:35.599
Rafael Bachmann: And we can see I sent 3 messages, but the channel only has 2.

218
00:28:35.820 --> 00:28:39.039
Rafael Bachmann: slots, so one is now parked in the sand.

219
00:28:39.540 --> 00:28:44.990
Rafael Bachmann: And let's click here now, because that means we take one of the websites.

220
00:28:45.180 --> 00:28:49.439
Rafael Bachmann: And the other one that was about to download is now in the buffer.

221
00:28:50.580 --> 00:28:54.200
Rafael Bachmann: We… Have now finished downloading it.

222
00:28:54.390 --> 00:28:59.360
Rafael Bachmann: it has become ready. And now, if I click here, we get a new one, right?

223
00:28:59.960 --> 00:29:05.940
Rafael Bachmann: And… I don't know, how do I get… This into the channel, actually.

224
00:29:06.460 --> 00:29:08.110
Rafael Bachmann: I think I have to click again.

225
00:29:08.500 --> 00:29:12.520
Rafael Bachmann: Yeah, and then it goes into the next part of the pipeline.

226
00:29:12.670 --> 00:29:18.570
Rafael Bachmann: What I want to demonstrate here is, let's say the processor is super slow, so let's fill up

227
00:29:18.680 --> 00:29:21.129
Rafael Bachmann: The futures unordered of the processor.

228
00:29:24.430 --> 00:29:27.400
Rafael Bachmann: It's now blocking the receiving.

229
00:29:27.840 --> 00:29:34.809
Rafael Bachmann: But the processes itself, they still run. Now, if I fill up… the state before.

230
00:29:37.570 --> 00:29:39.979
Rafael Bachmann: And then make the resources ready.

231
00:29:40.830 --> 00:29:42.640
Rafael Bachmann: And then park it.

232
00:29:42.790 --> 00:29:52.369
Rafael Bachmann: And then send another. You can see back pressure doing its thing. This guy was able to work even while this guy is currently blocked on work.

233
00:29:53.200 --> 00:29:55.070
Rafael Bachmann: So, it is even.

234
00:29:55.350 --> 00:30:01.320
Rafael Bachmann: Benefiting from parallelism if you have several cores, or if one is blocked and the other can work.

235
00:30:01.680 --> 00:30:02.819
Rafael Bachmann: It's also fine.

236
00:30:03.370 --> 00:30:14.039
Rafael Bachmann: And moreover, the downloader doesn't even know about this. It just regularly puts stuff in its working queue, and when it's done, it puts it in the sender, and that's it.

237
00:30:14.570 --> 00:30:18.519
Rafael Bachmann: That's the whole thing. And this way, you can make an entire pipeline.

238
00:30:18.660 --> 00:30:23.629
Rafael Bachmann: And none of the… I'm calling it object, but it's an actor, but it's also an object.

239
00:30:23.760 --> 00:30:26.349
Rafael Bachmann: Knows what is coming after it.

240
00:30:26.600 --> 00:30:30.299
Rafael Bachmann: in the pipeline. So you could as well take this channel handle here.

241
00:30:31.340 --> 00:30:46.310
Rafael Bachmann: And move it to a debug actor, or a logging actor, and then forward it through to the next one. Or you could have an arbitrator actor that decides, based on the result that came, to route the result to different other actors.

242
00:30:47.750 --> 00:30:50.399
Rafael Bachmann: Really, the sky's the limit here.

243
00:30:52.990 --> 00:30:55.559
Rafael Bachmann: Yeah, I've explained all this…

244
00:30:56.390 --> 00:31:03.410
Rafael Bachmann: Aha. One thing I haven't explained, it's in the animation, but I would have to click a lot, so I'm gonna spare you that.

245
00:31:03.860 --> 00:31:09.850
Rafael Bachmann: What would happen if the reader list here becomes empty? Well, this channel handle would drop.

246
00:31:10.340 --> 00:31:16.569
Rafael Bachmann: And then these messages would get processed. Then this actor would notice and would just shut down.

247
00:31:16.770 --> 00:31:21.600
Rafael Bachmann: And the shutdown would then propagate through the system till the very end, and then we would know

248
00:31:21.930 --> 00:31:26.180
Rafael Bachmann: everything has been processed. This is an example of graceful shutdown.

249
00:31:30.840 --> 00:31:33.630
Rafael Bachmann: Now let's isolate the pattern itself.

250
00:31:33.870 --> 00:31:36.619
Rafael Bachmann: For implementing this kind of actor.

251
00:31:38.600 --> 00:31:50.710
Rafael Bachmann: I am strongly in favor of having an actor be just its data. No channel handles, no sockets, nothing should be in the struct that

252
00:31:50.940 --> 00:31:54.939
Rafael Bachmann: Represents your actor, and we will see how this is useful in a moment.

253
00:31:56.240 --> 00:32:11.490
Rafael Bachmann: Also, your agent, if you let your agent code this, they will frequently put the data inside the actor inside an arcmutex, because they think, we're doing concurrent work, so everything has to be arcmutex, or whatever they think, they don't think, whatever they do.

254
00:32:12.250 --> 00:32:20.890
Rafael Bachmann: Don't do that. Tell your agent to never protect state inside an actor, because that's not the point. The actor is the protection layer here.

255
00:32:21.740 --> 00:32:26.689
Rafael Bachmann: And when we construct an Hector, we give it an initial version of that data, which is great for testing.

256
00:32:28.390 --> 00:32:36.180
Rafael Bachmann: Now, the messages that get sent is basically always an enum, because we have a multitude of messages represented by one type.

257
00:32:37.050 --> 00:32:44.550
Rafael Bachmann: These should own their data. The message truly goes by ownership into the actor, via the channel.

258
00:32:45.910 --> 00:32:59.159
Rafael Bachmann: Here we have a set message for our key value store. I didn't mention it specifically, but we have, let's say, a key-value store here, which is in a HashMap string string. Normally, I don't favor string as a type so much for this kind of thing, but it's a slide.

259
00:32:59.460 --> 00:33:03.110
Rafael Bachmann: And we have a set message, which can be sent to the KV store.

260
00:33:03.680 --> 00:33:06.699
Rafael Bachmann: Has a string and a val- a key and a value, both string.

261
00:33:06.880 --> 00:33:11.840
Rafael Bachmann: How do we implement the GET operation? Well, there's a key still, because we want to get a certain key.

262
00:33:12.120 --> 00:33:18.580
Rafael Bachmann: And then there's a reply, which is a channel. So we hand the actor a channel.

263
00:33:19.010 --> 00:33:22.470
Rafael Bachmann: in the message, Where it should put the reply.

264
00:33:23.520 --> 00:33:30.389
Rafael Bachmann: And the payload of that channel, of that one-shot channel, is of course, an option, because there might not be any value for that key.

265
00:33:33.390 --> 00:33:34.949
Rafael Bachmann: If you try to put

266
00:33:35.370 --> 00:33:50.059
Rafael Bachmann: references in your messages, you will end up in a world of pain. Alice Roel wrote this in her article in 2021, and it has not changed since. Also, you shouldn't. It's really fine to think of the message as an owned piece of data that goes into an actor.

267
00:33:51.370 --> 00:33:55.210
Rafael Bachmann: Now, the event loop is something every actor has.

268
00:33:55.650 --> 00:34:03.530
Rafael Bachmann: And I am in favor, and I'm advocating, for this specific signature of event loop. First of all, it's a

269
00:34:03.840 --> 00:34:04.870
Rafael Bachmann: method.

270
00:34:05.550 --> 00:34:09.020
Rafael Bachmann: In the input block of the KV store, it's async.

271
00:34:10.239 --> 00:34:14.049
Rafael Bachmann: Not sync, as some recommendations go out, we will see why.

272
00:34:14.710 --> 00:34:28.530
Rafael Bachmann: It's called event loop, you can call it anything, but event loop is a good name for this. And this signature here is a little bit unusual, because normally you'd put a reference here, but we want the method, the event loop method, to consume the actor.

273
00:34:28.670 --> 00:34:32.469
Rafael Bachmann: Because during the running of the event loop, nothing else can happen.

274
00:34:33.020 --> 00:34:37.040
Rafael Bachmann: with the actor. Only ever… Actual event loop things.

275
00:34:37.900 --> 00:34:43.389
Rafael Bachmann: and the runtime resources that the actor gets, which I told you shouldn't be in the struct.

276
00:34:43.739 --> 00:34:50.430
Rafael Bachmann: can now be in the remaining signature of the event loop function. This can be anything. One-shots, barriers.

277
00:34:50.710 --> 00:34:55.460
Rafael Bachmann: I don't know, cancellation tokens, anything that the async world has to offer.

278
00:34:55.790 --> 00:35:00.400
Rafael Bachmann: And it should be mutable if it's an MPSC, so that you can receive from it.

279
00:35:01.130 --> 00:35:07.889
Rafael Bachmann: Normally, you will have this kind of channel, certainly. Maybe more, but at least this MPSC receiver with your message type.

280
00:35:08.270 --> 00:35:15.560
Rafael Bachmann: At the crucial point, it should return a self, with a capital S, means it should return a KV store.

281
00:35:16.420 --> 00:35:20.320
Rafael Bachmann: Because it got one, it consumed one in the beginning, it should return the same one.

282
00:35:20.450 --> 00:35:34.909
Rafael Bachmann: And then we have here a while let. While let is kind of, if you have a select, but you have only one arm, you can write while let instead. So while receiving on the receiver yields us some message, we will handle the message.

283
00:35:35.780 --> 00:35:40.170
Rafael Bachmann: In this case, handling the message is synchronous. It can also be asynchronous, doesn't matter.

284
00:35:41.110 --> 00:35:43.169
Rafael Bachmann: And this will mutate self.

285
00:35:43.750 --> 00:35:53.139
Rafael Bachmann: We can, because we own it, and we have a mutable binding to it. And in the end, when receiving has returned none, we return self.

286
00:35:58.470 --> 00:35:59.640
Rafael Bachmann: the spawning.

287
00:35:59.640 --> 00:36:04.349
Gabor Szabo: There are a bunch of questions, I don't know if I should tell you, or wait till you have… okay.

288
00:36:04.350 --> 00:36:09.390
Rafael Bachmann: I'm… I'm right here in returning… in asking… in receiving questions, so…

289
00:36:09.390 --> 00:36:10.080
Gabor Szabo: Okay.

290
00:36:11.630 --> 00:36:12.680
Rafael Bachmann: So please ask.

291
00:36:12.820 --> 00:36:19.459
Gabor Szabo: Okay, so first of all, does it work like Q or queue in buffer? That's the first question I see.

292
00:36:19.930 --> 00:36:23.019
Rafael Bachmann: Yes. The MPSC is a queue.

293
00:36:24.010 --> 00:36:27.440
Rafael Bachmann: The only details that many people can queue.

294
00:36:28.390 --> 00:36:29.830
Gabor Szabo: Okay.

295
00:36:29.830 --> 00:36:31.240
Rafael Bachmann: How many people can enqueue.

296
00:36:33.170 --> 00:36:39.659
Gabor Szabo: Okay, then, that goes on. Just curious about, does it allocate heap or stack?

297
00:36:42.060 --> 00:36:43.130
Rafael Bachmann: Definitely heap.

298
00:36:45.230 --> 00:37:01.579
Rafael Bachmann: Because if you have… because the message has a certain size, we don't know, it's open, can be very big, and we have space for, let's say, 124 of them. That would quickly exhaust all stack space on a small system.

299
00:37:01.620 --> 00:37:10.500
Rafael Bachmann: Actually, what is happening is, if you look into the implementation of the MPSC inside Tokyo, it is, surprisingly enough, a linked list

300
00:37:10.870 --> 00:37:12.960
Rafael Bachmann: of… blocks.

301
00:37:13.670 --> 00:37:20.960
Rafael Bachmann: But the detail is… what is… what can be done there is if a block becomes available, because it has been received, it can be moved to the back.

302
00:37:21.320 --> 00:37:37.440
Rafael Bachmann: And this means sending will be quicker, so that doesn't have to reallocate. It's a very intricate implementation of this data structure, of this channel, and many attempts have been made to improve it even further, but for the general case, the MPSC is really a super-fast primitive.

303
00:37:41.140 --> 00:37:47.900
Gabor Szabo: then that's my question. What happens if there is a power filler somehow, so the system goes down, and some…

304
00:37:48.140 --> 00:37:50.189
Gabor Szabo: The tasks were already done.

305
00:37:50.810 --> 00:37:54.380
Gabor Szabo: And now, basically, everything is gone.

306
00:37:56.330 --> 00:38:03.990
Gabor Szabo: Does the system re-run the… The previous steps that were not finished yet.

307
00:38:05.190 --> 00:38:07.129
Rafael Bachmann: You would need persistence for this.

308
00:38:08.040 --> 00:38:21.800
Rafael Bachmann: And with this system, you can implement it. Normally, when there's a power failure, I mean, if your processor simply stops existing, nobody knows what your state is in. But normally, if there's a power failure, we get a certain signal in the system that we need to shut down.

309
00:38:21.970 --> 00:38:27.110
Rafael Bachmann: Yeah, and in this case, we can just persist this state, because we have self.

310
00:38:27.220 --> 00:38:31.789
Rafael Bachmann: And then the next time we construct a self, we use the constructor.

311
00:38:31.930 --> 00:38:48.710
Rafael Bachmann: to feed in the previous state. That's how it would need to be done, yes. There's nothing automatic here, we are not using an active framework or anything. We're basically just using the Tokyo primitives. Means, if we want to have persistence in phase of power failure, we would need to implement it.

312
00:38:49.060 --> 00:38:56.549
Rafael Bachmann: but also that gives us the control to do it in whichever way the system allows us to. I actually worked on a… yeah?

313
00:38:56.740 --> 00:38:57.589
Gabor Szabo: Go ahead, Will.

314
00:38:57.990 --> 00:39:07.690
Rafael Bachmann: I worked on a so-called board management controller, which was a tiny STM32 chip that detected the power failure way early.

315
00:39:07.840 --> 00:39:27.539
Rafael Bachmann: and then sent a signal on a digital input line for the CPU, and then the CPU was doing precisely these kinds of things. I don't know if it was using actors in the background, you can of course use it… do it in different ways, but this signal is really crucial, because you can basically act when messages happen. Or, the other alternative is that your actor

316
00:39:27.540 --> 00:39:39.009
Rafael Bachmann: if you someday have a system, and then the customer says, but we have power failures in space, surprise. Then what you can do is, you can change just the implementation of this actor.

317
00:39:39.130 --> 00:39:41.060
Rafael Bachmann: To persist everything.

318
00:39:41.290 --> 00:39:44.350
Rafael Bachmann: if your disk can handle this. And then…

319
00:39:44.750 --> 00:39:56.580
Rafael Bachmann: the rest of the system doesn't need to change, because it can't even know what the actor is doing inside. And then once the actor starts up again, it will see, aha, there is some persistent state, I'll handle that first, and then I'll proceed.

320
00:39:57.360 --> 00:40:07.649
Gabor Szabo: That's how… that's somehow internal to the… to the… to the actor, but probably the main issue would be to have the cues be persistent.

321
00:40:08.030 --> 00:40:08.700
Gabor Szabo: So, if.

322
00:40:11.880 --> 00:40:15.490
Gabor Szabo: So if two actors already did their job.

323
00:40:15.620 --> 00:40:23.000
Gabor Szabo: then they won't rerun their job. If in the middle of an actor, of the working of an actor, something happens.

324
00:40:23.240 --> 00:40:28.050
Gabor Szabo: then it's unclear what state you are in, right? It's the actor's internal state.

325
00:40:28.160 --> 00:40:29.250
Gabor Szabo: That's true.

326
00:40:29.250 --> 00:40:33.490
Rafael Bachmann: Yes, you could fix the actor to be aware of this.

327
00:40:33.950 --> 00:40:34.670
Gabor Szabo: Yeah.

328
00:40:34.670 --> 00:40:41.160
Rafael Bachmann: But the queue, as you said, the queue itself is not persistent. Not the MPC. The MPSC is not persistent in any way.

329
00:40:41.160 --> 00:40:41.820
Gabor Szabo: Yeah.

330
00:40:42.710 --> 00:40:45.720
Rafael Bachmann: I guess the way to fix this would be to allocate…

331
00:40:45.830 --> 00:40:48.369
Rafael Bachmann: Into something like a memory-mapped file.

332
00:40:49.000 --> 00:40:50.420
Rafael Bachmann: And use that heap.

333
00:40:51.400 --> 00:40:57.729
Rafael Bachmann: Pretty sure the MPC from Tokyo cannot do this. Pretty sure, also, channels exist that can do this.

334
00:40:59.350 --> 00:41:06.349
Rafael Bachmann: But that's a thing I haven't thought about. Of course, you need to persist the messages in the channel as well if you want to be actually…

335
00:41:06.830 --> 00:41:10.160
Rafael Bachmann: immune to power failure, yeah. Great question.

336
00:41:10.360 --> 00:41:13.170
Rafael Bachmann: I'll have to actually investigate how people do this.

337
00:41:13.640 --> 00:41:17.470
Gabor Szabo: Okay, there's another question here. Do we need a sync trade for this?

338
00:41:17.740 --> 00:41:18.320
Rafael Bachmann: Nope.

339
00:41:19.390 --> 00:41:20.990
Gabor Szabo: Okay, and see…

340
00:41:20.990 --> 00:41:23.190
Rafael Bachmann: Because there is no trade here.

341
00:41:23.590 --> 00:41:25.240
Rafael Bachmann: It's just an input block.

342
00:41:25.790 --> 00:41:36.519
Rafael Bachmann: And if anybody tries to sell you any kind of product there, using asyncTrade to do just Hector programming, just look at this video again, and you will realize you don't actually need it.

343
00:41:38.530 --> 00:41:41.880
Gabor Szabo: Okay, I will definitely look at the video again.

344
00:41:41.880 --> 00:41:42.540
Rafael Bachmann: Okay.

345
00:41:42.540 --> 00:41:45.419
Gabor Szabo: That's it, I think we are done with the questions for now.

346
00:41:46.050 --> 00:41:55.000
Rafael Bachmann: Great. I just have a little personal crusade against the overuse of asyncTrade, and also the overuse of frameworks to do actor programming.

347
00:41:55.490 --> 00:41:59.329
Rafael Bachmann: it has a long history. Ask me when we meet for a beer.

348
00:42:01.780 --> 00:42:05.379
Rafael Bachmann: Okay, leave the spawning to the user, we… We were just here, yes.

349
00:42:05.840 --> 00:42:10.729
Rafael Bachmann: Okay, the… we saw that the event loop method is async.

350
00:42:11.780 --> 00:42:20.730
Rafael Bachmann: Some other approaches of doing this will actually have this method be sync, and call it run, and then have a TokyoSpawn inside.

351
00:42:22.030 --> 00:42:23.840
Rafael Bachmann: With the future of that?

352
00:42:23.960 --> 00:42:33.759
Rafael Bachmann: it might seem convenient, but it's actually super inconvenient. If you're lucky, then they return you a join handle to the Tokyo task, but it ties to Tokyo, and…

353
00:42:33.880 --> 00:42:41.840
Rafael Bachmann: really, maybe you don't want to spawn. Read the blog post if you're curious about why you might want to do other things.

354
00:42:42.260 --> 00:42:49.539
Rafael Bachmann: The short gist of it is if your event loop is async, Then you can spawn…

355
00:42:49.660 --> 00:42:51.670
Rafael Bachmann: It yourself as the user.

356
00:42:52.160 --> 00:43:02.520
Rafael Bachmann: Or you can not spawn it, and put it just in an await directly, in a unit test, or you can put it in joint set, or you can combine it with other futures in a select.

357
00:43:02.970 --> 00:43:04.130
Rafael Bachmann: Or, or, or.

358
00:43:04.570 --> 00:43:06.740
Rafael Bachmann: It's really just much more flexible to…

359
00:43:07.160 --> 00:43:15.420
Rafael Bachmann: have the event loop be async, and then if the user wants to spawn it, they can do it, because then they can also access the handle to the total task.

360
00:43:16.780 --> 00:43:19.129
Rafael Bachmann: And the Hector itself doesn't know any of this.

361
00:43:21.050 --> 00:43:27.150
Rafael Bachmann: Okay, actor handles is a subject, not too against it, but I would say don't do it.

362
00:43:27.260 --> 00:43:32.559
Rafael Bachmann: An Hector handle is a dedicated struct which holds a…

363
00:43:32.730 --> 00:43:38.450
Rafael Bachmann: sender, and then exposes a few operations on it. Convenience operations, they call it.

364
00:43:38.720 --> 00:43:39.530
Rafael Bachmann: But…

365
00:43:39.760 --> 00:43:48.739
Rafael Bachmann: The MPS sender has so many, if it's an MPSC, has so many great functions, such as waiting in a future until it's closed.

366
00:43:48.980 --> 00:44:00.539
Rafael Bachmann: try sending, meaning you're not blocked, you just get a failure immediately. Reserving, cloning, all these things, you would either have to forward them from your Hector handle type, or you would lose access to them.

367
00:44:00.790 --> 00:44:05.090
Rafael Bachmann: Yeah? And if your convenience function is just sending a message.

368
00:44:05.810 --> 00:44:09.040
Rafael Bachmann: Meh, just construct the enum in place, it's fine.

369
00:44:11.760 --> 00:44:19.320
Rafael Bachmann: it's really quite a bit easier. What you can do is you can make a freestanding function that takes this

370
00:44:19.990 --> 00:44:28.689
Rafael Bachmann: MPSC sender, which you hold, and takes the key, and then constructs the… the one-shot channel that it needs for the reply.

371
00:44:28.860 --> 00:44:35.889
Rafael Bachmann: Sends it along in the message, and then wraps the response in some, if it worked, and returns it.

372
00:44:36.370 --> 00:44:46.670
Rafael Bachmann: But this is also kind of boilerplatey, so what you can do is you can use an extension trait here, not async trade, just normal extension trade, on MPSC Sender. You can.

373
00:44:47.330 --> 00:44:59.610
Rafael Bachmann: not necessarily advocating for it, but if you like this kind of convenience, then do it. Also, if you make conference slides, do it, because the following slides will pretend that this extension trait exists. We will see.

374
00:45:00.630 --> 00:45:20.469
Rafael Bachmann: This is now the second most important slide in the whole presentation, but don't take a picture of it. It was funny, during Rust Lab, people were, taking pictures of this, and I said, like, no, no, don't, don't, don't, because this is actually a wrong way to do it, but it's still good to inspect it. This is a test, a Tokyo test, means we can write async before it.

375
00:45:21.330 --> 00:45:28.350
Rafael Bachmann: We construct an MPSC, then we spawn our KV store, event loop.

376
00:45:28.530 --> 00:45:38.789
Rafael Bachmann: like I have suggested. We use the extension trait on the TX to set the value of A to 1, string 1,

377
00:45:38.930 --> 00:45:40.829
Rafael Bachmann: We await that, it can fail.

378
00:45:41.000 --> 00:45:42.709
Rafael Bachmann: That's why we question mark it.

379
00:45:42.940 --> 00:45:49.720
Rafael Bachmann: Then, just to give the actor some time to store this value of 1 in the A, we sleep.

380
00:45:50.290 --> 00:45:54.830
Rafael Bachmann: 100 milliseconds, shouldn't hurt, right? And because it's an asynchronous sleep, we need to await it.

381
00:45:55.130 --> 00:45:57.820
Rafael Bachmann: After this, we call…

382
00:45:58.030 --> 00:46:06.169
Rafael Bachmann: get twice, once with A, once with B. This one should get us the string 1, this should get us the option of none.

383
00:46:07.050 --> 00:46:10.189
Rafael Bachmann: And then we assert on the state that we got.

384
00:46:11.030 --> 00:46:12.780
Rafael Bachmann: And this kinda works.

385
00:46:14.390 --> 00:46:16.820
Rafael Bachmann: But look, the join handle here…

386
00:46:17.600 --> 00:46:25.839
Rafael Bachmann: is gone. Means if the task panics after we… we do something with it, we will never know.

387
00:46:27.670 --> 00:46:30.059
Rafael Bachmann: And also this sleep.

388
00:46:30.980 --> 00:46:34.840
Rafael Bachmann: is a giant anti-pattern. If you have any sleeps in your tests.

389
00:46:35.910 --> 00:46:42.949
Rafael Bachmann: just trust me on this. I've learned this lesson too many times. Just re-architect the system so that no sleep

390
00:46:43.330 --> 00:46:48.210
Rafael Bachmann: is necessary in the tests at all. It has to be deterministic, as it's not a test.

391
00:46:48.610 --> 00:46:51.179
Rafael Bachmann: And I'll show you in the next slide how this can be done.

392
00:46:52.430 --> 00:47:02.220
Rafael Bachmann: Also, the state of the KV store is completely moved into the Tokyo task, and it's never… it's never re-accessible, so yeah. Now comes the most important slide.

393
00:47:02.390 --> 00:47:09.549
Rafael Bachmann: I'll walk you through what is done here, because it's the same kind of idea, but there are some crucial differences.

394
00:47:09.670 --> 00:47:14.109
Rafael Bachmann: Same Tokyo test, same async, also MPC channel.

395
00:47:15.560 --> 00:47:19.060
Rafael Bachmann: But we do now enqueue the thing first.

396
00:47:20.420 --> 00:47:23.559
Rafael Bachmann: with a set, which enqueues on the MPSC,

397
00:47:24.320 --> 00:47:28.880
Rafael Bachmann: Then we call get twice, just like before, just in a different place.

398
00:47:29.210 --> 00:47:38.700
Rafael Bachmann: This means our MPC channel now has 3 things waiting in it, right? 3 things in the queue. And now we do something that is slightly unexpected.

399
00:47:39.330 --> 00:47:40.910
Rafael Bachmann: We drop the TX.

400
00:47:41.300 --> 00:47:45.429
Rafael Bachmann: Our messages are safe, because they are in the receiver buffer.

401
00:47:45.790 --> 00:47:49.779
Rafael Bachmann: But we only ever constructed one sender, and now we dropped it.

402
00:47:50.540 --> 00:47:54.299
Rafael Bachmann: Means, we have a receiver that has no senders.

403
00:47:54.750 --> 00:47:56.840
Rafael Bachmann: It just has 3 things in its queue.

404
00:47:57.240 --> 00:47:59.710
Rafael Bachmann: Now we construct the KV store.

405
00:48:00.820 --> 00:48:03.790
Rafael Bachmann: Then we run the event loop on it.

406
00:48:04.080 --> 00:48:07.100
Rafael Bachmann: And we awaited. No spawning, just awaiting.

407
00:48:07.750 --> 00:48:17.599
Rafael Bachmann: And we saw the event loop is async, so we can await it until it finishes. And when does it finish? It finishes when both conditions are met.

408
00:48:18.380 --> 00:48:21.389
Rafael Bachmann: No more messages in the channel, and no more senders.

409
00:48:21.870 --> 00:48:25.529
Rafael Bachmann: And after it ran 3 times, both of these conditions will be met.

410
00:48:27.230 --> 00:48:30.979
Rafael Bachmann: The event loop, when it finishes, gives us back the store.

411
00:48:32.420 --> 00:48:33.240
Rafael Bachmann: Right?

412
00:48:34.550 --> 00:48:38.489
Rafael Bachmann: And at this point, we can just assert on the final state of the store.

413
00:48:38.810 --> 00:48:40.960
Rafael Bachmann: These are our two asserts from before.

414
00:48:41.340 --> 00:48:52.000
Rafael Bachmann: And now, we can even assert on other properties of this store, because we own it, we have it, it's not in any task anywhere. There is actually no task involved. No sleep, no task, nothing.

415
00:48:53.460 --> 00:48:55.440
Rafael Bachmann: And this is completely deterministic.

416
00:48:56.270 --> 00:48:59.239
Rafael Bachmann: This is what this pattern enables, among other things.

417
00:49:01.160 --> 00:49:12.429
Rafael Bachmann: This has profound influence on the architecture of your system, the back pressure we discussed, the graceful shutdown we saw it, the parallelism for free we saw it in the pipeline actor example.

418
00:49:12.540 --> 00:49:17.550
Rafael Bachmann: And we never lock anywhere. Of course, we do lock inside the channels.

419
00:49:18.140 --> 00:49:21.949
Rafael Bachmann: But we don't lock manually, so we cannot make mistakes there.

420
00:49:24.070 --> 00:49:33.420
Rafael Bachmann: Let's talk as well about the costs of this, because in theory, a ArcMutex design can have, in certain

421
00:49:33.550 --> 00:49:35.490
Rafael Bachmann: Cases, better performance.

422
00:49:36.650 --> 00:49:55.680
Rafael Bachmann: But it's not that the actor is, like, bad performance pattern. It simply has different performance characteristics, because it can, for example, it can wait on a socket until a message comes in, and then it can process that immediately. Or it can actually utilize parallelism quite a bit better. It can utilize batching.

423
00:49:55.770 --> 00:49:58.709
Rafael Bachmann: Maybe we'll see in a sec- in a second, in the next slide, I think.

424
00:50:00.350 --> 00:50:15.230
Rafael Bachmann: And then a second complexity… second cost is the complexity. It is async. We have to understand the channel APIs, we have to understand tasks, futures, there are different crates which offer different utilities, so there's… there's a bit of a complexity cost there.

425
00:50:15.240 --> 00:50:22.319
Rafael Bachmann: Then there's something that tripped me out in the beginning quite a bit, which is the question, who has the receiver? Let's say you have some sender.

426
00:50:22.770 --> 00:50:24.459
Rafael Bachmann: And you want to send it something.

427
00:50:24.640 --> 00:50:43.329
Rafael Bachmann: the receiver, you have to now find, where does the sender come from? Probably another method, probably another method, and then you find the construction of the channel, then you find the receiver, then you go, who gets past the receiver? It's a little bit like in the old days, when we were in C, and we were wondering, who has references to this global as well as us?

428
00:50:43.660 --> 00:50:55.359
Rafael Bachmann: Of course, on an entirely different level. This can be a little bit confusing. It's just a mantle tax. But imagine what the cost is in an arcmutex design. There, you wonder who else has the arc.

429
00:50:55.670 --> 00:50:58.890
Rafael Bachmann: It's even broader. You can't really follow it easily.

430
00:50:59.300 --> 00:51:02.219
Rafael Bachmann: Because it might be cloned around and renamed and stuff.

431
00:51:02.710 --> 00:51:14.030
Rafael Bachmann: Yeah, then it can happen that you have to box your messages. This happens in the case where your message type, and I said there should be owned data in the message type.

432
00:51:14.330 --> 00:51:16.729
Rafael Bachmann: Becomes very big.

433
00:51:17.220 --> 00:51:25.530
Rafael Bachmann: especially when one message is very big and the others are very small, then Clippy will eventually warn you and say, look, there's a huge size difference between the variants.

434
00:51:25.670 --> 00:51:26.780
Rafael Bachmann: Try boxing.

435
00:51:27.120 --> 00:51:35.439
Rafael Bachmann: And this doesn't violate the rule of not having references in the message, because a box is not a reference, a box is a box, even though it is a reference to the heap.

436
00:51:36.000 --> 00:51:50.480
Rafael Bachmann: And so it's fine by the rules, it just means you might have another level of boxing, if you have huge messages. In that case, I would advise to look if you can restructure your system, because a huge message is also maybe a sign that something is… some responsibility is creeping.

437
00:51:51.590 --> 00:51:56.760
Rafael Bachmann: The final, enemy here, and it's maybe the biggest one, is the deadlock risk.

438
00:51:57.540 --> 00:52:08.030
Rafael Bachmann: let's say you have two bounded MPSCs, and you have two actors, and they are pointing to each other. So, Hector A sends to actor B,

439
00:52:08.380 --> 00:52:19.310
Rafael Bachmann: and the channel fills up, and actor B actually sends to actor A on the reverse side, then once actor A stops processing, because this buffer is full.

440
00:52:19.740 --> 00:52:25.110
Rafael Bachmann: And then Hector B also sends messages, and it fills up, and it doesn't dequeue.

441
00:52:25.550 --> 00:52:37.269
Rafael Bachmann: the messages from A, then you have a deadlock situation. Also, this is kind of terrible, if you have this kind of situation with two actors pointing to each other, or even one actor pointing to itself.

442
00:52:37.850 --> 00:52:45.690
Rafael Bachmann: There cannot ever be shut down, because the count can never reach zero. They're keeping each other alive, it's a kind of curious case of actor nepotism.

443
00:52:47.420 --> 00:52:49.060
Rafael Bachmann: Alleviation for this…

444
00:52:49.540 --> 00:53:05.619
Rafael Bachmann: First of all, the performance problem. You can batch, and therefore gain a lot of performance over even ArcMutex designs. Means you can, in an MPSC example, you can just dequeue up to 100 messages at a time, and then process them quickly.

445
00:53:05.750 --> 00:53:14.110
Rafael Bachmann: So if system load gets higher, your processing speed gets higher. That's what you want. That's the really amortization of this per-message overhead.

446
00:53:14.430 --> 00:53:19.080
Rafael Bachmann: And the second problem, and this is maybe the most important point in itself.

447
00:53:19.350 --> 00:53:24.630
Rafael Bachmann: is use a directed acyclic graph for your Hector topology.

448
00:53:24.910 --> 00:53:33.580
Rafael Bachmann: This means information only flows one way. Directed acyclic graph is a graph where no such nepotism exists, so no cycles.

449
00:53:33.780 --> 00:53:38.719
Rafael Bachmann: And, directed comes, of course, without saying, because messages go in a certain direction.

450
00:53:39.000 --> 00:53:53.640
Rafael Bachmann: I just… if you simulate your system in your head, just think, or if you draw it in a piece of paper, it will be much easier if it's a DAG, and the way that you will see it is that you can draw an arrow and say, this is the way information flows in this system.

451
00:53:53.740 --> 00:54:03.809
Rafael Bachmann: Yeah, sometimes information flows back, for example, on a one-shot channel. Well, a one-shot channel never deadlocks, so that's fine. So if, for any potentially blocking channel.

452
00:54:04.040 --> 00:54:05.830
Rafael Bachmann: There are others as well.

453
00:54:06.410 --> 00:54:19.900
Rafael Bachmann: apart from MPSC, for any channel that has a direction and can be bounded, just make it point in that way that it can never be blocked on another channel channel. And then you will have deadlock freedom.

454
00:54:20.160 --> 00:54:36.370
Rafael Bachmann: You will have natural shutdown, and you can show this to your management, because it looks nice on a piece of paper, and people can trace the messages. Recently, I even built a dashboard that shows this, and every time a message goes from an actor, you can see, like, a small little blip moving on between the two.

455
00:54:36.640 --> 00:54:38.879
Rafael Bachmann: Then that works just best when it's a tag.

456
00:54:41.520 --> 00:54:46.210
Rafael Bachmann: Okay, natural shutdown, I feel like we have discussed aplenty.

457
00:54:47.720 --> 00:54:48.520
Rafael Bachmann: Yeah.

458
00:54:49.080 --> 00:54:57.269
Rafael Bachmann: maybe just to focus on this final point. If you keep a sender in an actor that sends to that same actor.

459
00:54:57.720 --> 00:55:00.249
Rafael Bachmann: Then, this actor is indestructible.

460
00:55:00.540 --> 00:55:04.240
Rafael Bachmann: Because to… Be able to quit.

461
00:55:04.420 --> 00:55:06.139
Rafael Bachmann: It would have to…

462
00:55:06.390 --> 00:55:16.470
Rafael Bachmann: remove that sender, yeah, but the count in the receiver will never reach zero. Of course, you can do manual things, but, like, a self-sending actor is a bit of an anti-pattern as well, don't do it.

463
00:55:16.940 --> 00:55:18.229
Rafael Bachmann: Is my advice.

464
00:55:18.730 --> 00:55:26.340
Rafael Bachmann: Okay, I mentioned a couple times other channels exist, and it's important to know them, because your design might, at some point.

465
00:55:26.580 --> 00:55:35.719
Rafael Bachmann: need them. It's surprisingly how far just the MPC broadcast, watch, and OneShot can get you, which are the channels that are in Tokyo, but also in STD.

466
00:55:35.920 --> 00:55:38.420
Rafael Bachmann: The difference being that the ones in Tokyo are async.

467
00:55:38.920 --> 00:55:49.569
Rafael Bachmann: They get you really far, but sometimes you have to reach into the ecosystem. MPMC is a nice one. It's many producers, many consumers.

468
00:55:49.840 --> 00:55:52.369
Rafael Bachmann: Or, I guess, multi-producer, multi-consumer.

469
00:55:52.530 --> 00:55:53.610
Rafael Bachmann: There…

470
00:55:53.870 --> 00:56:03.079
Rafael Bachmann: a message that is sent from the producer reaches exactly one consumer. There can be many consumers, it's kind of a work queue.

471
00:56:03.080 --> 00:56:19.369
Rafael Bachmann: situation. The broadcast is, from the SED, or from Tokyo, or from anywhere, is a kind of queue where many receivers exist, and each message that gets sent to the broadcast gets cloned for every receiver.

472
00:56:19.720 --> 00:56:21.810
Rafael Bachmann: Once they… once they receive it.

473
00:56:22.550 --> 00:56:26.859
Rafael Bachmann: This has the nuance that it can be that one of the receivers is slow.

474
00:56:27.600 --> 00:56:34.189
Rafael Bachmann: And in that case, we have choice to make as a channel implementation. Either we make everybody suffer.

475
00:56:34.630 --> 00:56:47.049
Rafael Bachmann: by that one slow receiver, or we make that slow receiver suffer by dropping the oldest message that they haven't seen, and then making space for the new one. And that's the choice that most broadcast implementations take.

476
00:56:47.210 --> 00:56:49.709
Rafael Bachmann: Means it can be also not blocking.

477
00:56:49.910 --> 00:56:54.419
Rafael Bachmann: But it means you can lose messages, if you are too slow in fetching them.

478
00:56:56.130 --> 00:56:58.889
Rafael Bachmann: The watch channel is useful for, kind of.

479
00:56:59.220 --> 00:57:06.420
Rafael Bachmann: a reduced case of the broadcast. It's if you want a value to be seen in your system, but you don't care about the history.

480
00:57:07.160 --> 00:57:09.470
Rafael Bachmann: Because it hasn't have… doesn't have a buffer.

481
00:57:09.590 --> 00:57:13.710
Rafael Bachmann: And anybody that has a sender to the watch can overwrite the value in it.

482
00:57:14.790 --> 00:57:26.240
Rafael Bachmann: And anybody who has a receiver can read the actual current one, or wait until it has changed. This is very useful for storing, for example, you could have a configuration struct in your application.

483
00:57:26.500 --> 00:57:30.300
Rafael Bachmann: And there is maybe an actor that watches the file system.

484
00:57:30.850 --> 00:57:31.690
Rafael Bachmann: with…

485
00:57:32.060 --> 00:57:44.719
Rafael Bachmann: You know, the utilities of your operating system that notify you when files change. And when the user changes the config file, the actor notices, parses the config again, and writes the updated value into a watch channel.

486
00:57:45.650 --> 00:57:57.009
Rafael Bachmann: At this point, the entire system, anybody who has a receiver of this watch channel, sees, aha, the config has changed, and then they do whatever they need to do to internally change their configuration.

487
00:57:57.300 --> 00:58:01.689
Rafael Bachmann: And that's how you would… Implement live config changes.

488
00:58:02.840 --> 00:58:10.299
Rafael Bachmann: Embassy is a runtime to… Run on mostly embedded bare metal systems.

489
00:58:10.550 --> 00:58:17.830
Rafael Bachmann: And they offer a PubSub channel, which is kind of nice, mostly probably on embedded systems, not get too much into it.

490
00:58:18.500 --> 00:58:26.160
Rafael Bachmann: The point here, this is by far not all the channels that are in the ecosystem, is that… the point is that, your…

491
00:58:26.850 --> 00:58:35.970
Rafael Bachmann: Desired target architecture really is determined by the channels you use more than the actors, even, because the channels determine who gets to talk with who.

492
00:58:36.290 --> 00:58:47.590
Rafael Bachmann: And if you've seen them before, maybe naturally you will see, when you need an architecture, how you need to structure your system in order to facilitate one of these channels, and then to facilitate the actual problem you're trying to solve.

493
00:58:49.130 --> 00:58:55.360
Rafael Bachmann: As a reminder, there is one thing that's better than an actor, and that's no actor. Like, if you…

494
00:58:55.520 --> 00:58:57.920
Rafael Bachmann: are designing some system, you will…

495
00:58:58.260 --> 00:59:01.910
Rafael Bachmann: If you are anything like me, you will reach the point where you

496
00:59:02.020 --> 00:59:08.540
Rafael Bachmann: Have a bit too many actors, and then you can start slicing and… Chopping from your system.

497
00:59:08.860 --> 00:59:10.550
Rafael Bachmann: The actors that you don't need?

498
00:59:12.610 --> 00:59:16.659
Rafael Bachmann: In the best case, you will end up at a system that doesn't have an actor at all.

499
00:59:17.080 --> 00:59:19.099
Rafael Bachmann: Many times, you won't get that lucky.

500
00:59:22.340 --> 00:59:25.540
Rafael Bachmann: Okay, there is no Rustector framework.

501
00:59:26.490 --> 00:59:28.159
Gabor Szabo: Can I ask you a question?

502
00:59:28.160 --> 00:59:28.690
Rafael Bachmann: Yes.

503
00:59:28.690 --> 00:59:30.410
Gabor Szabo: What do you mean by no actor?

504
00:59:30.680 --> 00:59:33.160
Rafael Bachmann: No, Hector, just kind of computation.

505
00:59:34.720 --> 00:59:40.660
Gabor Szabo: Isn't just, like… regular code, think through one after… Yeah.

506
00:59:42.180 --> 00:59:45.000
Gabor Szabo: That's how usually you start, no?

507
00:59:45.420 --> 01:00:02.329
Rafael Bachmann: Right, if your problem is solvable adequately, without using actors, well, then do that. It's maybe a funny way of saying it, because I think it sounds funny. But really, the main message here is if you don't use… if you don't need actors, don't use them.

508
01:00:03.600 --> 01:00:05.230
Rafael Bachmann: Does that answer your question?

509
01:00:06.470 --> 01:00:19.999
Gabor Szabo: well, yeah, you have a price, right? It means that maybe you have various tasks, and one task is slower, and the other could have been… could work faster.

510
01:00:20.000 --> 01:00:20.340
Rafael Bachmann: Yes.

511
01:00:20.340 --> 01:00:24.220
Gabor Szabo: If they were separate things, you're actors, but…

512
01:00:24.810 --> 01:00:29.079
Gabor Szabo: So you're… the problem is solvable, it might be just slower.

513
01:00:29.970 --> 01:00:33.990
Rafael Bachmann: Yes, so if you have an actor-shaped problem, by all means, go for it.

514
01:00:34.250 --> 01:00:39.800
Rafael Bachmann: Like, in more cases than not, it will be just Much better than the alternatives.

515
01:00:40.460 --> 01:00:43.910
Rafael Bachmann: I really stand by that. I'm saying, like.

516
01:00:44.350 --> 01:00:51.969
Rafael Bachmann: For example, if you come from a Java world, you will tend, maybe, to make every class an actor.

517
01:00:53.190 --> 01:00:56.149
Rafael Bachmann: And then you will have actors that just hold data.

518
01:00:57.920 --> 01:01:00.429
Rafael Bachmann: You can do that, it's also not terrible.

519
01:01:00.590 --> 01:01:04.839
Rafael Bachmann: But it's too much Hector in that system, yeah?

520
01:01:05.040 --> 01:01:06.300
Rafael Bachmann: In that case.

521
01:01:07.180 --> 01:01:24.420
Rafael Bachmann: this is fine, but there's a thing that's better than it, which is not using actors at all, and actually using structs and methods, and having the system not be asynchronous. I guess this is the delineation. An actor is useful, and this is quoting Alice Rule, when it encapsulates an actual resource.

522
01:01:24.570 --> 01:01:26.680
Rafael Bachmann: A database handle, a socket.

523
01:01:26.800 --> 01:01:29.060
Rafael Bachmann: you know, this kind of thing, F-file.

524
01:01:29.830 --> 01:01:38.079
Rafael Bachmann: an operating system file handle, something like that. It should encapsulate an actual, real-world resource, and facilitate access to it.

525
01:01:38.960 --> 01:01:40.760
Gabor Szabo: It could be one CPU, huh?

526
01:01:43.120 --> 01:01:56.020
Rafael Bachmann: Maybe no. I wouldn't say. The one thing that actors aren't great for is computation. If you want to do really heavy-duty computation, maybe Rayon is better. Rayon is…

527
01:01:56.020 --> 01:01:59.010
Gabor Szabo: I didn't think about computation, but yeah, so…

528
01:01:59.330 --> 01:02:03.749
Gabor Szabo: even short bursts of CPU time, but…

529
01:02:04.000 --> 01:02:07.869
Rafael Bachmann: Yeah, I guess, really, actors are great at waiting.

530
01:02:08.150 --> 01:02:11.069
Rafael Bachmann: Not so great at working.

531
01:02:11.750 --> 01:02:12.910
Gabor Szabo: Okay.

532
01:02:12.910 --> 01:02:15.390
Rafael Bachmann: Because you have the sequentiality.

533
01:02:15.930 --> 01:02:21.639
Rafael Bachmann: And it's all… actors are kind of a bureaucrat sweat dream, because there's an entity.

534
01:02:21.940 --> 01:02:28.219
Rafael Bachmann: That you can send a letter to, and then they will process that letter, and do the necessary state changes in the rest of the system.

535
01:02:28.680 --> 01:02:32.379
Rafael Bachmann: And bureaucrats are not known for working very quickly.

536
01:02:32.380 --> 01:02:34.460
Gabor Szabo: do it whenever they have time.

537
01:02:34.460 --> 01:02:34.870
Rafael Bachmann: Yes.

538
01:02:34.870 --> 01:02:36.050
Gabor Szabo: We timber, yeah.

539
01:02:36.050 --> 01:02:40.269
Rafael Bachmann: And you never know what you have to do precisely to make them do the thing, you know?

540
01:02:40.690 --> 01:02:43.539
Rafael Bachmann: Yes, yeah, that's… There are a couple of… yeah.

541
01:02:43.650 --> 01:02:52.439
Gabor Szabo: There are a couple of more questions here. One from earlier. What does self-handle message look like? That was a question a couple of slides ago, I just didn't want to…

542
01:02:52.990 --> 01:02:54.550
Gabor Szabo: Yeah, interrupt.

543
01:02:56.370 --> 01:02:57.109
Rafael Bachmann: This one.

544
01:02:58.510 --> 01:03:00.180
Gabor Szabo: I think so, yeah.

545
01:03:00.490 --> 01:03:05.690
Rafael Bachmann: Yes, yes. Well, it can be anything. I'm trying to think of an example.

546
01:03:06.230 --> 01:03:10.120
Rafael Bachmann: Let's say this is the event loop of a server.

547
01:03:11.730 --> 01:03:12.800
Rafael Bachmann: chat server.

548
01:03:16.390 --> 01:03:20.960
Rafael Bachmann: Then the tasks, which are responsible for each user.

549
01:03:21.410 --> 01:03:27.570
Rafael Bachmann: We'll hold the socket, communicating to that user. And when a message comes in from that user.

550
01:03:28.130 --> 01:03:30.980
Rafael Bachmann: It will arrive… Here.

551
01:03:32.140 --> 01:03:39.209
Rafael Bachmann: And the message would be something like, an enum with a variant that says username and content.

552
01:03:39.700 --> 01:03:41.109
Rafael Bachmann: Let's keep it simple.

553
01:03:42.330 --> 01:03:51.479
Rafael Bachmann: then handle message would go into a, let's say, HashMap inside itself, And look up…

554
01:03:52.210 --> 01:03:59.539
Rafael Bachmann: The username in that HashMap, It would get, then, a history of messages from that user.

555
01:03:59.650 --> 01:04:01.830
Rafael Bachmann: And it would append to that history.

556
01:04:02.650 --> 01:04:10.859
Rafael Bachmann: This would be an example where self-handle could be synchronous, because mutating a hash map is synchronous.

557
01:04:12.690 --> 01:04:16.449
Rafael Bachmann: In another case, handle may have to be async.

558
01:04:16.980 --> 01:04:21.270
Rafael Bachmann: For example, if it entails sending messages itself.

559
01:04:22.630 --> 01:04:33.130
Rafael Bachmann: yeah, let's say you're translating… let's say you're a proxy. You get messages in some kind of format from kind of socket, and your job is to turn them to JSON,

560
01:04:33.310 --> 01:04:35.169
Rafael Bachmann: and send them on MQTT.

561
01:04:36.350 --> 01:04:39.610
Rafael Bachmann: In which case, handle would be the conversion.

562
01:04:40.480 --> 01:04:45.640
Rafael Bachmann: in this kind of alternative would be the conversion and the sending on the MQTT.

563
01:04:46.390 --> 01:04:55.190
Rafael Bachmann: Here we have an example of an Hector design that is maybe a bit bloated, because what you could do in that case is use this kind of design.

564
01:04:55.360 --> 01:04:57.960
Rafael Bachmann: Yeah, have a message arrive in Protobuff.

565
01:04:59.070 --> 01:05:04.220
Rafael Bachmann: Then be transformed in one actor, to JSON.

566
01:05:05.540 --> 01:05:23.430
Rafael Bachmann: Slightly anti-patterned, because you're only doing, like, a computation thing, but it's probably fine, because both of them are really fast. Then go to the next actor, which would then publish it onto MQTT. Because the conversion of protobuf onto JSON has nothing to do with MQTT, so you would split them architecturally.

567
01:05:23.830 --> 01:05:30.400
Rafael Bachmann: And then you could also publish on a different medium, if later desired, and you would not have to change the first actor.

568
01:05:33.340 --> 01:05:38.090
Rafael Bachmann: Did I actually answer the question about the self-handle? I hope so.

569
01:05:38.090 --> 01:05:52.809
Gabor Szabo: I'm not sure. My understanding is the handle, that first of all, it can be either async or… it seems that you did answer the question to the person who asked, so that the handle can either be async or… or sync.

570
01:05:53.790 --> 01:06:04.420
Gabor Szabo: It doesn't matter. Or not that it doesn't matter, but it can be both. Yes, it can be both. And basically, whatever handle is, is the job of the… of that,

571
01:06:05.090 --> 01:06:09.739
Gabor Szabo: Hector. So whatever the issue should be, that's, that's implemented in the handle.

572
01:06:09.890 --> 01:06:13.609
Rafael Bachmann: It's the heart. It's the heart of the business logic of the bureaucrat, yes.

573
01:06:13.610 --> 01:06:15.690
Gabor Szabo: Yeah, business logic, that would be the right word.

574
01:06:15.690 --> 01:06:19.929
Rafael Bachmann: business logic. You don't need to call it handle, that's not, like, it can be…

575
01:06:20.100 --> 01:06:24.369
Rafael Bachmann: forward, or whatever the… it actually handles a very generic name.

576
01:06:24.370 --> 01:06:25.319
Gabor Szabo: do some stuff.

577
01:06:25.450 --> 01:06:31.760
Gabor Szabo: Yeah. Can we make an Hector framework with async trait? That's…

578
01:06:31.970 --> 01:06:33.199
Rafael Bachmann: Yes, we can.

579
01:06:35.470 --> 01:06:36.280
Gabor Szabo: Okay.

580
01:06:36.550 --> 01:06:37.460
Gabor Szabo: The question was…

581
01:06:37.460 --> 01:06:39.930
Rafael Bachmann: Whether we can, not whether we should, alright?

582
01:06:40.400 --> 01:06:56.229
Gabor Szabo: Yeah, yeah, that was the question. What do you think on atomic design principle, as it is used in front-end, where atom, molecules, organism are assembled from the scratch by deduplicating and reusing them?

583
01:06:56.380 --> 01:07:02.309
Gabor Szabo: How this can be used, For the back-end design principle.

584
01:07:02.530 --> 01:07:07.190
Gabor Szabo: as per your experience, or combine actual design with atomic work.

585
01:07:07.190 --> 01:07:07.850
Rafael Bachmann: Hmm.

586
01:07:08.470 --> 01:07:10.000
Rafael Bachmann: I've never heard of it.

587
01:07:10.380 --> 01:07:13.469
Rafael Bachmann: But the way you read it, it sounds great.

588
01:07:14.310 --> 01:07:24.140
Rafael Bachmann: Mmm… a detour to Alan Kay again, he actually used cells, like biological cells, as a…

589
01:07:24.590 --> 01:07:31.209
Rafael Bachmann: maybe foundational primitive for this kind of thing, where the message being some kind of

590
01:07:31.360 --> 01:07:36.680
Rafael Bachmann: Molecule or ion would cross the cell barrier, and that would tell some other cell to do a thing.

591
01:07:37.890 --> 01:07:49.050
Rafael Bachmann: This is the… maybe the foundational idea of the actors as we envisioned them. You were saying, cells combine into molecules and then into organisms.

592
01:07:49.730 --> 01:07:52.070
Rafael Bachmann: I guess the whole thing could be the organism?

593
01:07:52.800 --> 01:07:56.690
Rafael Bachmann: And then, what would a cell… what would be a…

594
01:07:57.220 --> 01:08:02.830
Rafael Bachmann: molecule is the question, I guess. Because I only see cells and the organism right now.

595
01:08:03.650 --> 01:08:06.540
Rafael Bachmann: Hmm. And what about front-end?

596
01:08:07.340 --> 01:08:11.490
Rafael Bachmann: I guess it… for me, I can say it makes sense to organize it like this in the backend.

597
01:08:12.130 --> 01:08:17.699
Rafael Bachmann: About the front end, I don't know so much in general, so I wouldn't know. Deduplicating the…

598
01:08:17.890 --> 01:08:25.629
Rafael Bachmann: the common parts. Yeah, that's the approach. I mean, the whole thing sounds extremely like what I'm advocating here.

599
01:08:25.760 --> 01:08:33.639
Rafael Bachmann: Because deduplicating things strewn about the system and moving them into one actor is kind of how we arrive at this kind of architecture.

600
01:08:33.840 --> 01:08:39.830
Rafael Bachmann: Yeah, would be curious to chat after the presentation. Maybe we can find more parallels, even.

601
01:08:44.410 --> 01:08:54.059
Gabor Szabo: Okay, there was also a link that I will include in the, in the notes later on, so… and we can discuss it, we can continue discussing it after the presentation, definitely.

602
01:08:54.390 --> 01:08:58.140
Gabor Szabo: Great. Sorry, that's… that's… we are done with the questions for now.

603
01:08:58.380 --> 01:09:00.409
Rafael Bachmann: Alright, then let's wrap it up.

604
01:09:05.420 --> 01:09:12.660
Rafael Bachmann: We had this… Okay, more messages from Ellen K.

605
01:09:12.779 --> 01:09:25.510
Rafael Bachmann: I have apologized profusely over the last 20 years for making up the term object-oriented, because as soon as it started to be misapplied, I realized that I should have used a much more process-oriented form of it. He's trying to say… use Tokyo tasks.

606
01:09:27.080 --> 01:09:39.659
Rafael Bachmann: also, just as an aside, a dig against C++. He did not have C++ in mind. He's referring specifically to inheritance here, he didn't even mention Java. It wasn't that big at the time.

607
01:09:40.870 --> 01:09:43.510
Rafael Bachmann: But yeah, inheritance plays no part.

608
01:09:43.850 --> 01:09:48.769
Rafael Bachmann: But… There's… there's a… there's a nuance here, is it this one?

609
01:09:51.479 --> 01:09:52.340
Rafael Bachmann: Yes.

610
01:09:52.770 --> 01:09:57.650
Rafael Bachmann: The last point, which is the maybe most extreme parallel to the OOP.

611
01:09:58.720 --> 01:10:02.640
Rafael Bachmann: Imagine you are holding a sender to a actor.

612
01:10:03.560 --> 01:10:06.160
Rafael Bachmann: The only thing you know is the message type.

613
01:10:06.610 --> 01:10:13.869
Rafael Bachmann: You don't know what is even the actor type behind it, because all you hold is, let's say, MPSC, sender of a message.

614
01:10:14.520 --> 01:10:20.999
Rafael Bachmann: That's the same as holding a V-table pointer, like a virtual pointer to an object.

615
01:10:21.860 --> 01:10:27.660
Rafael Bachmann: Because you don't know, is it the mock behind it? Is it the implementation for Windows? Is it the implementation for Linux? Is the…

616
01:10:28.000 --> 01:10:30.459
Rafael Bachmann: implementation for QNX.

617
01:10:30.970 --> 01:10:42.249
Rafael Bachmann: This sender of a message is really like a V-table, and is even later bound than a V-table, so extreme late binding of all things is covered better by the sender than the V-table.

618
01:10:43.610 --> 01:10:48.390
Rafael Bachmann: The hiding of state process is a hell of a lot covered, because a task

619
01:10:48.910 --> 01:10:50.969
Rafael Bachmann: has a boundary, a Tokyo Task.

620
01:10:51.650 --> 01:10:57.210
Rafael Bachmann: And nothing can get into it, and we can see this by the tick static bound, but let's not get into it.

621
01:10:57.610 --> 01:11:05.050
Rafael Bachmann: And the only messaging part, as well, is covered. Like, this is really an implementation of LNK's messaging idea.

622
01:11:06.100 --> 01:11:16.550
Rafael Bachmann: If we call the objects tasks, we've replaced the two words, we're just fine here. And we can have actual OOP, which I call OOOP, which is original OOP.

623
01:11:17.070 --> 01:11:24.469
Rafael Bachmann: So if anybody asks you, is Rust object-oriented? You can now say, yes, it is object-oriented.

624
01:11:24.580 --> 01:11:26.129
Rafael Bachmann: In the original sense.

625
01:11:28.360 --> 01:11:29.220
Rafael Bachmann: And that's it.

626
01:11:30.650 --> 01:11:32.950
Gabor Szabo: Nice way of saying that.

627
01:11:34.810 --> 01:11:52.030
Gabor Szabo: Well, thank you very much. Are there any more questions that you would like to ask people in the chat who would like to ask it for during… during the video, or shall we wrap this up and go to the…

628
01:11:52.210 --> 01:12:01.309
Gabor Szabo: more, freer, chat, where we are just, chatting without, off the record, exactly.

629
01:12:02.080 --> 01:12:06.809
Gabor Szabo: Mmm… I'll wait for a couple of more seconds in case there are questions.

630
01:12:06.930 --> 01:12:18.269
Gabor Szabo: But it seems no, so Rafael, I would really like to thank you for this presentation. It was excellent, and I would like to also thank everyone who were here.

631
01:12:18.350 --> 01:12:29.209
Gabor Szabo: and ask questions, or those who were here but didn't ask questions, that's also great. And, we hope to keep this conversation after the,

632
01:12:29.810 --> 01:12:49.100
Gabor Szabo: After we stop the video, and if you're watching this in YouTube, reminder just to like the video and follow the channel, and that below the video you will find links to the various things that were mentioned here, maybe also through the slides, we'll discuss it with Rafael, and to his LinkedIn profile, so you can talk to him.

633
01:12:49.100 --> 01:12:50.830
Gabor Szabo: and also…

634
01:12:51.620 --> 01:13:11.590
Gabor Szabo: there is a link to the future events, so you can look at other events and hopefully join us at some of the live events, where you can ask also questions and discuss with other people the topic that we are covering. So thank you very much for watching this, and thank you very much for the presentation.

635
01:13:11.890 --> 01:13:13.649
Gabor Szabo: And, goodbye!

