const btn = document.getElementById("themeToggle");

btn.onclick = () => {
    document.body.classList.toggle("light");

    if(document.body.classList.contains("light")){
        btn.innerHTML = "☀️";
    }else{
        btn.innerHTML = "🌙";
    }
};body{
    margin:0;
    font-family:Arial, sans-serif;
    background:#0f172a;
    color:white;
    transition:0.4s;
}

body.light{
    background:#f5f5f5;
    color:#111;
}

#themeToggle{
    position:fixed;
    top:20px;
    right:20px;
    width:50px;
    height:50px;
    border:none;
    border-radius:50%;
    background:#ffffff20;
    backdrop-filter:blur(10px);
    color:white;
    font-size:22px;
    cursor:pointer;
    transition:0.3s;
}

body.light #themeToggle{
    background:#222;
    color:#fff;
}