Here is a list of TODOs for the future.

- Add [Armv8 (64 bit)](https://github.com/Douvi/AndroidFFmpeg/commit/815bfafc618df87b7a4dfd64ddea7c1ac94ff80e)

- Enable [multithread support](https://github.com/appunite/AndroidFFmpeg/commit/74e3a01a045f5f174c1889aecc94278d23d2f25f)
       - Grab the number of cores in java and send it as c arguments
       - set this statement as number of cores
```
    //enable multi-thread decode video, 
    //the thread_count should be match with the cpu cores,
    //you can get this form java or use cpufeature lib
    //here I am fixed it with 4.
    if (ctx->codec_type == AVMEDIA_TYPE_VIDEO) {
        ctx->thread_count = 4;
    }
```

- Fix [memset to match original source](https://github.com/appunite/AndroidFFmpeg/commit/b5c9271adfd1a0ddcb0a30a269b78c3c5e594707)

   - Remove my code added and test if this actually works

- [Playing video without audio track] (https://github.com/appunite/AndroidFFmpeg/commit/50cfb7646877e21bcf5edd452591bdab079ff181) with [fix](https://github.com/appunite/AndroidFFmpeg/commit/4476826ea87972f41eb485fcab82bb50ddb04921)

Last update was June 19
