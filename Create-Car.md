# Create a Car Entry

The **Create** operation is used to add a new car into the system. Here, we'll define a function to create a car entry in the database.

### Example Code:

```php
<?php
// create.php
header('Content-Type: application/json');
require 'config.php';

$data = json_decode(file_get_contents('php://input'), true);

if (!$data || empty($data['make']) || empty($data['model']) || empty($data['year']) || empty($data['price'])) {
    http_response_code(400);
    echo json_encode(['error' => 'Make, Model, Year, and Price are required']);
    exit;
}

try {
    $insertResult = $collection->insertOne([
        'make' => $data['make'],
        'model' => $data['model'],
        'year' => $data['year'],
        'price' => $data['price'],
        'created_at' => new MongoDB\BSON\UTCDateTime()
    ]);

    echo json_encode([
        'message' => 'Car added successfully',
        'id' => (string) $insertResult->getInsertedId()
    ]);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' => 'Failed to add car', 'details' => $e->getMessage()]);
}
?>
