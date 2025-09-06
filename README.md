<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8" />
	<title>Mapbox GL JS Example</title>
	<meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
	
	<!-- Mapbox GL CSS -->
	<link href="https://api.mapbox.com/mapbox-gl-js/v3.0.1/mapbox-gl.css" rel="stylesheet" />

	<style>
		body { margin: 0; padding: 0; }
		#map { position: absolute; top: 0; bottom: 0; width: 100%; }
	</style>
</head>
<body>
	<div id="map"></div>

	<!-- Mapbox GL JS -->
	<script src="https://api.mapbox.com/mapbox-gl-js/v3.0.1/mapbox-gl.js"></script>
	<script>
		mapboxgl.accessToken = 'pk.eyJ1IjoiaGFyb2xka2VuIiwiYSI6ImNtZjF2emVoNTIzODEya3F5M3VtcjRyaWQifQ.zmgmXLz-HbRZjDgpydQEPA';
		
		const map = new mapboxgl.Map({
			container: 'map',
			style: 'mapbox://styles/mapbox/streets-v12', // Standard style
			center: [121.0659, 14.5896], // Pasig example
			zoom: 12
		});
	</script>
</body>
</html>
