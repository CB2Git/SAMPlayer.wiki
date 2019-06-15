如下，默认集成了所有的ijk so,所以打包的时候会将这些so全部打包进去
```
implementation "tv.danmaku.ijk.media:ijkplayer-armv7a:${versions.ijk}"
implementation "tv.danmaku.ijk.media:ijkplayer-armv5:${versions.ijk}"
//implementation "tv.danmaku.ijk.media:ijkplayer-arm64:${versions.ijk}"
implementation "tv.danmaku.ijk.media:ijkplayer-x86:${versions.ijk}"
//implementation "tv.danmaku.ijk.media:ijkplayer-x86_64:${versions.ijk}"
```

所以你应该使用如下配置决定你需要打包哪些so

```
ndk {
    abiFilters "armeabi"
}
```