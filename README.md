# EX 08 - CAMU Schedule using Bootstrap
## Date: 08/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
//index.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CAMU Schedule - Pukazh Gnana Vaendhar J</title>
  
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="d-flex flex-column min-vh-100 bg-light">

  <nav class="navbar navbar-dark bg-primary px-4 shadow-sm">
    <span class="navbar-brand mb-0 h1">CAMU Schedule</span>
  </nav>

  <main class="container my-4 flex-grow-1">
    <div class="text-center mb-4">
      <h2 class="fw-bold">Class Timetable</h2>
      <p class="text-muted mb-1">B.E. Computer Science and Engineering</p>
      <p class="fw-semibold text-secondary">PUKAZH GNANA VAENDHAR J (26019545)</p>
    </div>

    <div class="table-responsive shadow-sm mb-4">
      <table class="table table-bordered table-striped table-hover text-center align-middle mb-0">
        <thead class="table-dark">
          <tr>
            <th>Day / Time</th>
            <th>8.00 - 9.30</th>
            <th>9.45 - 11.15</th>
            <th>11.30 - 1.00</th>
            <th>1.15 - 2.45</th>
            <th>3.00 - 4.30</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th class="table-secondary">Monday</th>
            <td>FWAD</td>
            <td>FCC</td>
            <td rowspan="6" class="table-warning fw-bold align-middle">L<br>U<br>N<br>C<br>H</td>
            <td class="text-muted">FREE SLOT</td>
            <td>CA</td>
          </tr>
          <tr>
            <th class="table-secondary">Tuesday</th>
            <td>FWAD</td>
            <td>PYT</td>
            <td>DE</td>
            <td>EDM</td>
          </tr>
          <tr>
            <th class="table-secondary">Wednesday</th>
            <td>FCC</td>
            <td class="text-muted">FREE SLOT</td>
            <td class="text-muted">FREE SLOT</td>
            <td>CA</td>
          </tr>
          <tr>
            <th class="table-secondary">Thursday</th>
            <td class="text-muted">FREE SLOT</td>
            <td>PYT</td>
            <td>CDS</td>
            <td class="text-muted">FREE SLOT</td>
          </tr>
          <tr>
            <th class="table-secondary">Friday</th>
            <td>DE</td>
            <td class="text-muted">FREE SLOT</td>
            <td class="text-muted">FREE SLOT</td>
            <td class="text-muted">FREE SLOT</td>
          </tr>
          <tr>
            <th class="table-secondary">Saturday</th>
            <td>PYT</td>
            <td>EDM</td>
            <td>FWAD</td>
            <td class="text-muted">FREE SLOT</td>
          </tr>
        </tbody>
      </table>
    </div>

    <div class="table-responsive shadow-sm">
      <table class="table table-bordered table-sm text-center align-middle mb-0">
        <thead class="table-dark">
          <tr>
            <th>S.No</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>1</td>
            <td>19AI301</td>
            <td>Python Programming (PYT)</td>
          </tr>
          <tr>
            <td>2</td>
            <td>19AI302</td>
            <td>Engineering Design and Modelling (EDM)</td>
          </tr>
          <tr>
            <td>3</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
          </tr>
          <tr>
            <td>4</td>
            <td>19CS305</td>
            <td>Computer Architecture (CA)</td>
          </tr>
          <tr>
            <td>5</td>
            <td>19CS547</td>
            <td>Fundamentals of Cryptocurrency (FCC)</td>
          </tr>
          <tr>
            <td>6</td>
            <td>19EE404</td>
            <td>Digital Electronics (DE)</td>
          </tr>
          <tr>
            <td>7</td>
            <td>19EY708</td>
            <td>Career Development Skills (CDS)</td>
          </tr>
        </tbody>
      </table>
    </div>
  </main>

  <footer class="bg-dark text-white text-center py-3 mt-auto">
    <small>&copy; 2026 Created by Pukazh Gnana Vaendhar J | B.E. CSE</small>
  </footer>

</body>
</html>
```

## OUTPUT:

<img width="1920" height="1080" alt="Screenshot (75)" src="https://github.com/user-attachments/assets/77fad67a-8d75-4958-acd1-a34fe666f134" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
