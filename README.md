<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Paginate Student Records</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .container { max-width: 400px; margin: auto; }
    ul { padding: 0; list-style: none; }
    li { background: #f4f4f4; padding: 8px; margin: 5px 0; border-radius: 4px; }
    button { padding: 8px 12px; margin: 10px; }
  </style>
</head>
<body>
<div class="container">
  <h3>Student Records (Paginated)</h3>
  <ul id="studentList"></ul>

  <button onclick="prevPage()">Previous</button>
  <span id="pageInfo"></span>
  <button onclick="nextPage()">Next</button>
</div>

<script>
  // Sample student data (You can extend to 100s)
  const students = [];
  for (let i = 1; i <= 50; i++) {
    students.push("Student " + i);
  }

  let currentPage = 1;
  const recordsPerPage = 10;

  function displayStudents() {
    const list = document.getElementById("studentList");
    list.innerHTML = "";

    let start = (currentPage - 1) * recordsPerPage;
    let end = start + recordsPerPage;
    let paginatedStudents = students.slice(start, end);

    paginatedStudents.forEach(student => {
      let li = document.createElement("li");
      li.textContent = student;
      list.appendChild(li);
    });

    document.getElementById("pageInfo").textContent =
      "Page " + currentPage + " of " + Math.ceil(students.length / recordsPerPage);
  }

  function nextPage() {
    if (currentPage < Math.ceil(students.length / recordsPerPage)) {
      currentPage++;
      displayStudents();
    }
  }

  function prevPage() {
    if (currentPage > 1) {
      currentPage--;
      displayStudents();
    }
  }

  window.onload = displayStudents;
</script>
</body>
</html>
