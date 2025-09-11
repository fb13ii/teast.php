<?php
$host = "localhost";    
$user = "root";          
$password = "";        
$dbname = "S910";
// إنشاء الاتصال
$conn = new mysqli($host, $user, $password, $dbname);

// التحقق من نجاح الاتصال
if ($conn->connect_error) {
    die("فشل الاتصال: " . $conn->connect_error);
}
?>
