document.getElementById("welcomeBtn").onclick = function() {
document.getElementById("welcomeMsg").textContent = "أهلاً بيكي في صفحتي البحثية عن الذكاء الاصطناعي";
alert("أهلاً بيكي في صفحتي البحثية!");
};
document.getElementById("colorBtn").onclick = function() {
document.body.style.backgroundColor = "#fff3d6";
};
document.getElementById("toggleBtn").onclick = function() {
let box = document.getElementById("moreInfo");
if (box.style.display === "none") {
box.style.display = "block";
} else {
box.style.display = "none";
}
};
