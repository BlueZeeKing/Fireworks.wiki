The update function from the Fireworks class should run in a constant loop. It handles moving the particles. If it is not run in a loop fireworks will not launch. It takes no parameters.
#### Example:
```javascript
function update () {
    fireworks.update();
    requestAnimationFrame(update);
}
requestAnimationFrame(update);
```

[⬅️ Back](https://github.com/BlueZeeKing/Fireworks/wiki/Fireworks-class)