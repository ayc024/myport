# Hai this is my new file!
* I am practice web design in my class
* This is my first website
* How does it look?

---
```
# code block
printf("Welcome to my website!");
```
[My favorite song right now](https://open.spotify.com/track/0e4u0sFRGxHL4U2iFBrUvZ?si=b7332541e22b4c39)
**This is Cigarette Smoke by Olivia Rodrigo**

![Potato](https://i.pinimg.com/736x/af/6c/fa/af6cfa2c9498248cfabcdefafee9f7d8.jpg)

---
<button id="toggle-btn">Show Image</button>
<br><br>
<img id="secret-img" src="[your-image.png](https://i.pinimg.com/736x/78/20/fb/7820fb6580460f783c0637ad2eb3c6eb.jpg)" alt="Potato Studying" style="display: none; width: 300px;">

<script>
  const btn = document.getElementById("toggle-btn");
  const img = document.getElementById("secret-img");

  btn.addEventListener("click", () => {
    if (img.style.display === "none") {
      img.style.display = "block";
      btn.textContent = "Hide Image";
    } else {
      img.style.display = "none";
      btn.textContent = "Show Image";
    }
  });
</script>
