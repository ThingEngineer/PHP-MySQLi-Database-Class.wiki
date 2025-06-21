
<?php
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "mission_db";

$conn = new mysqli($servername, $username, $password, $dbname);

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $location = $_POST["location"];
    $voice = $_POST["voice"];
    $mission = $_POST["mission"];
    $place = $_POST["place"];

    $sql = "CREATE TABLE IF NOT EXISTS mission (
        location INT,
        voice VARCHAR(255),
        mission VARCHAR(255),
        place VARCHAR(255)
    )";

    if ($conn->query($sql) !== TRUE) {
        echo "Error creating table: " . $conn->error;
}

    $sql = "INSERT INTO mission (location, voice, mission, place) VALUES ('$location', '$voice', '$mission', '$place')";

    if ($conn->query($sql) === TRUE) {
        echo "Data inserted successfully.";
    } else {
        echo "Error inserting data: " . $conn->error;
    }
}

$conn->close();
?>
<center>
<body bgcolor="#0000ff">
<form action="" method="post">
<h1><marquee behavior="scroll" direction="left">WELCOME TO CID TEAMS</marquee></h1>
<img src="ganesh1.jpg" height=100 width=100><br>
    <label for="location">Location:</label>
    <input type="text" id="location" name="location"><br><br>
    <label for="voice">Voice:</label>
    <select id="voice" name="voice">
        <option value="">Select an option</option>
        <option value="Kuku">Kuku</option>
        <option value="Kuchipudiya">Kuchipudiya</option>
    </select><br><br>
    <label for="mission">Mission:</label>
    <input type="text" id="mission" name="mission"><br><br>
    <label for="place">Place:</label>
    <input type="text" id="place" name="place"><br><br>
    <input type="submit" value="Submit">   
	<input type="reset" value="Clear">
</form>
</body>
</center>