- https://qiita.com/iiishokoiii/items/3037d6d01248502aee68
- https://cly7796.net/blog/javascript/manipulate-the-video-in-javascript/
- https://www.materialpot.com/javascript/video/

# 作例
``` html
<!DOCTYPE html>
<html>

<head>
	<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-beta/css/bootstrap.min.css"
		integrity="sha384-/Y6pD6FV/Vv2HJnA6t+vslU6fwYXjCFtcEpHbNJ0lyAFsXTsjBbfaDjzALeQsN6M"
		crossorigin="anonymous" />
</head>

<body>
	<div class="container p-5">
		<div class="row p-4">
			<video id="video" src="./input.mp4" width="600">
				<p>test</p>
			</video>
		</div>
		<div class="row">
			<div class="col">
				<button class="btn btn-primary" onclick="run()">再生</button>
			</div>
			<div class="col">
				<button class="btn btn-secondary" onclick="pause()">一時停止</button>
			</div>
			<div class="col">
				<button class="btn btn-secondary" onclick="stop()">停止</button>
			</div>
			<div class="col">
				<button class="btn btn-secondary" onclick="load()">ロード</button>
			</div>

		</div>
		<div class="row">
			<div class="col">
				<div id="state">state</div>
			</div>
			<div class="col">
				<div id="duration">duration</div>
			</div>
		</div>
		<div class="row">
			<div class="col">
				<label control="form-label">Start</label>
				<input id="form" class="form-control">
			</div>
			<div class="col">
				<label control="form-label">End</label>
				<input class="form-control" id="endform" />
			</div>
		</div>
	</div>
</body>
<script>
	function run() {
		var v = document.getElementById("video");
		v.currentTime = document.getElementById("form").value;
		v.play();
	}

	function stop() {
		var v = document.getElementById("video");
		v.pause();
		v.currentTime = 0;
	}

	function pause() {
		const v = document.getElementById("video");
		v.pause();
	}

	function load() {
		var v = document.getElementById("video");
		v.load();
	}

	const v = document.getElementById("video");
	var state = document.getElementById("state");
	v.addEventListener("timeupdate", function () {
		if (document.getElementById("endform").value != "") {
			if (v.currentTime > document.getElementById("endform").value) {
				v.pause();
			}

		}
		if (v.currentTime !== 0) {
			state.textContent = timeConvert(v.currentTime);
			// state.textContent = v.currentTime;
			document.getElementById("duration").textContent = timeConvert(
				v.duration
			);
		} else {
			state.textContent = "0:00";
		}
	});

	function timeConvert(time) {
		var sec = Math.floor(time);
		var msec = ((time - sec) * 100).toFixed(0);
		return sec + ":" + msec;
	}
</script>

</html>
```