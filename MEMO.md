# ファイル読み込みに関して
## 問題点
- react (javascript)側からローカルのファイルは呼び出せない
  - これが実現すると強力なウイルスができてしまうから
## 解決策
- ファイルパスを指定したときにrust側で指定したファイルを`meissner/src`にコピーして名前は`pre_video.mp4`とかにする。
- react側からはsrc内の`pre_video.mp4`を呼び出すことができる。
- 以下のようにして`import`する
``` javascript
import video_file from "./pre_video.mp4"
```