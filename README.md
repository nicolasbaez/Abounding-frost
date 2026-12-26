# Abounding-frost
Time is a labyrinth of repeating cycles.

![buh](https://github.com/nicolasbaez/Abounding-frost/blob/main/xp089.gif)
```javascript
setup = (_) => createCanvas((w = 500), w, WEBGL);
k = 81;
draw = (_) => {
  clear();
  normalMaterial();
  h = w / 2;
  for (i = -h; i < h; i += h / 8) {
    for (j = -h; j < h; j += h / 8) {
      p = createVector(i, j, 0);
      p.add(k * cos(i + k), k * sin(j + k), k * tan(i + j + k));
      push();
      translate(p.x, p.y, p.z);
      box(noise(i, j, k) * 32);
      pop();
    }
  }
  if (k == 81) {
    saveGif("xp089.gif", 666, { delay: 0, units: "frames" });
  }
  k += 0.03;
};
