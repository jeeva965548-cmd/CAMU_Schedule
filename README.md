# Ex08 CAMU Schedule using Bootstrap
## Date:19-12-2026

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
'''
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>CAMU Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand" href="#">CAMU Schedule</a>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="container mt-4">

        <h2 class="text-center mb-4">Class Timetable</h2>

        <!-- Responsive Table -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover text-center">

                <thead class="table-dark">
                    <tr>
                        <th>S.No</th>
                        <th>Time</th>
                        <th>Subject</th>
                        <th>Faculty</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <td>1</td>
                        <td>8:00 - 9:30</td>
                        <td>Python</td>
                        <td>Faculty 1</td>
                    </tr>

                    <tr>
                        <td>2</td>
                        <td>9:45 - 11:15</td>
                        <td>Computer Architecture</td>
                        <td>Faculty 2</td>
                    </tr>

                    <tr>
                        <td>3</td>
                        <td>1:15 - 2:45</td>
                        <td>Web Application</td>
                        <td>Faculty 3</td>
                    </tr>

                    <tr>
                        <td>4</td>
                        <td>3:00 - 4:30</td>
                        <td>Software Engineering</td>
                        <td>Faculty 4</td>
                    </tr>
                </tbody>

            </table>

        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-primary text-white text-center p-3 mt-4">
        <p class="mb-0">Designed by Jeeva S | AIML</p>
    </footer>

</body>
</html>

'''

## OUTPUT:
![alt text](<Screenshot 2026-12-21 180516.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
