<?php
$hashed_password = "";
$verify_result = "";

// Handle Hashing
if (isset($_POST['hash'])) {
    $password = $_POST['password'];
    $hashed_password = password_hash($password, PASSWORD_DEFAULT);
}

// Handle Verification
if (isset($_POST['verify'])) {
    $password_to_check = $_POST['password'];
    $stored_hash = $_POST['stored_hash'];

    if (password_verify($password_to_check, $stored_hash)) {
        $verify_result = "Match ✅";
    } else {
        $verify_result = "No Match ❌";
    }
}
?>

<!DOCTYPE html>
<html>
<head>
    <title>Password Hash & Verify</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<div class="container mt-5">
    <h1 class="text-center mb-4">Password Hash & Verify</h1>

    <!-- Single Form with Input and Two Buttons -->
    <form method="post" class="p-4 border rounded shadow bg-white mx-auto" style="max-width: 400px;">
        <div class="mb-3">
            <label for="password" class="form-label">Enter Password:</label>
            <input type="password" name="password" id="password" class="form-control" required>
        </div>
        <input type="hidden" name="stored_hash" value="<?php echo $hashed_password; ?>">
        <div class="d-flex justify-content-between">
            <input type="submit" name="hash" class="btn btn-success me-2 w-50" value="Hash Password">
            <input type="submit" name="verify" class="btn btn-primary w-50" value="Verify Password">
        </div>
    </form>

    <?php if ($hashed_password !== ""): ?>
        <div class="alert alert-info text-center mt-3 mx-auto" style="max-width:400px;">
            <b>Hashed Password:</b><br><?php echo $hashed_password; ?>
        </div>
    <?php endif; ?>

    <?php if ($verify_result !== ""): ?>
        <div class="alert alert-warning text-center mt-3 mx-auto" style="max-width:400px;">
            <b>Verification Result:</b><br><?php echo $verify_result; ?>
        </div>
    <?php endif; ?>
</div>

</body>
</html>