<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Student CRUD Demo (Mongoose + Node.js)</title>
  <style>
    body { font-family: sans-serif; padding: 20px; }
    input, button { margin: 5px 0; padding: 8px; width: 200px; }
    table { margin-top: 20px; border-collapse: collapse; width: 100%; }
    th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }
  </style>
</head>
<body>

  <h1>Student Management</h1>

  <h2>Add / Update Student</h2>
  <form id="studentForm">
    <input type="hidden" id="studentId" value="">
    <label>Name: <input type="text" id="name" required></label><br>
    <label>Roll No: <input type="number" id="roll" required></label><br>
    <label>Age:     <input type="number" id="age"  required></label><br>
    <button type="submit">Save Student</button>
  </form>

  <h2>Students List</h2>
  <table id="studentsTable">
    <thead>
      <tr><th>Name</th><th>Roll No</th><th>Age</th><th>Actions</th></tr>
    </thead>
    <tbody></tbody>
  </table>

  <script>
    const form      = document.getElementById('studentForm');
    const tblBody   = document.querySelector('#studentsTable tbody');
    const idInput   = document.getElementById('studentId');
    const nameInput = document.getElementById('name');
    const rollInput = document.getElementById('roll');
    const ageInput  = document.getElementById('age');

    async function fetchStudents() {
      const res = await fetch('http://localhost:5000/api/students');
      const students = await res.json();
      tblBody.innerHTML = '';
      students.forEach(s => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td>${s.name}</td>
          <td>${s.roll}</td>
          <td>${s.age}</td>
          <td>
            <button onclick="editStudent('${s._id}')">Edit</button>
            <button onclick="deleteStudent('${s._id}')">Delete</button>
          </td>`;
        tblBody.appendChild(tr);
      });
    }

    form.addEventListener('submit', async e => {
      e.preventDefault();
      const student = {
        name: nameInput.value,
        roll: parseInt(rollInput.value),
        age:  parseInt(ageInput.value)
      };
      const id = idInput.value;
      let url    = 'http://localhost:5000/api/students';
      let method = 'POST';
      if (id) {
        url = `${url}/${id}`;
        method = 'PUT';
      }
      await fetch(url, {
        method : method,
        headers: { 'Content-Type': 'application/json' },
        body   : JSON.stringify(student)
      });
      idInput.value   = '';
      nameInput.value = '';
      rollInput.value = '';
      ageInput.value  = '';
      fetchStudents();
    });

    window.editStudent = async id => {
      const res = await fetch(`http://localhost:5000/api/students/${id}`);
      const s   = await res.json();
      idInput.value   = s._id;
      nameInput.value = s.name;
      rollInput.value = s.roll;
      ageInput.value  = s.age;
    };

    window.deleteStudent = async id => {
      await fetch(`http://localhost:5000/api/students/${id}`, { method: 'DELETE' });
      fetchStudents();
    };

    // On page load
    fetchStudents();
  </script>

</body>
</html>
