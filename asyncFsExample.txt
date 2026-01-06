const fs = require("fs").promises;

async function createFile() {
  try {
    await fs.writeFile(
      "sample.txt",
      "This is a file created using async/await.........."
    );
    console.log("File created successfully!");
  } catch (err) {
    console.error("Error:", err);
  }
}

createFile();
