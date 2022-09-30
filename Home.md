const fetchDataBtn = document.querySelector("#fetchdata");
const result = document.querySelector("#result");

// gets data from API and sets the content of #result div
async function getData() {
  result.innerText = "Loading....";
  try {
    const res = await fetch("https://api.github.com/users/gulshansainis");
    const jsonResult = await res.json();
    result.innerText = JSON.stringify(jsonResult, null, 2);
  } catch (error) {
    console.log(error);
  }
}

// add event listener for #fetchdata button
fetchDataBtn.addEventListener("click", getData);
