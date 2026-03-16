<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Привет, мир!</h1>
    <script src="script.js"></script>
</body>
</html>
# // core/Map.js
class WorldMap {
    constructor(canvasId) {
        this.canvas = document.getElementById(canvasId);
        this.ctx = this.canvas.getContext('2d');
        this.provinces = new Map();
        this.selectedProvince = null;
        this.zoom = 1;
        this.offset = { x: 0, y: 0 };
    }

    async loadMapData() {
        // Загрузка геоданных провинций (TopoJSON/GeoJSON)
        const response = await fetch('/data/provinces.json');
        const data = await response.json();
        
        data.features.forEach(feature => {
            const province = new Province(
                feature.id,
                feature.properties,
                feature.geometry.coordinates
            );
            this.provinces.set(province.id, province);
        });
        
        this.render();
    }

    render() {
        this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
        this.ctx.save();
        this.ctx.translate(this.offset.x, this.offset.y);
        this.ctx.scale(this.zoom, this.zoom);
        
        // Рендерим провинции
        this.provinces.forEach(province => {
            this.renderProvince(province);
        });
        
        // Рендерим границы
        this.renderBorders();
        this.ctx.restore();
    }

    renderProvince(province) {
        this.ctx.beginPath();
        this.ctx.fillStyle = this.getProvinceColor(province);
        this.ctx.strokeStyle = '#333';
        this.ctx.lineWidth = 0.5;
        
        // Отрисовка полигона провинции
        province.paths.forEach(path => {
            this.ctx.moveTo(path[0][0], path[0][1]);
            for(let i = 1; i < path.length; i++) {
                this.ctx.lineTo(path[i][0], path[i][1]);
            }
        });
        
        this.ctx.fill();
        this.ctx.stroke();
    }

    getProvinceColor(province) {
        if(province.controller === 'player') return '#4CAF50';
        if(province.controller === 'enemy') return '#F44336';
        return '#9E9E9E'; // Нейтральные
    }
}

// models/Province.js
class Province {
    constructor(id, properties, geometry) {
        this.id = id;
        this.name = properties.name;
        this.controller = properties.controller || 'neutral';
        this.terrain = properties.terrain; // 'plains', 'forest', 'mountain', 'urban'
        this.resources = {
            steel: properties.steel || 0,
            aluminum: properties.aluminum || 0,
            rubber: properties.rubber || 0,
            tungsten: properties.tungsten || 0,
            chromium: properties.chromium || 0,
            oil: properties.oil || 0
        };
        this.infrastructure = properties.infrastructure || 50; // 0-100%
        this.victoryPoints = properties.victoryPoints || 0;
        this.connections = properties.connections || []; // ID соседних провинций
        this.paths = geometry;
        this.units = [];
    }
}