function displayMessage() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("Hello from the Promise!");
        }, 1000);
    });
}

displayMessage().then((msg) => {
    console.log(msg);
});

