
#### 4. **Update Operation - `update.md`**
```markdown
# Update a Car Entry

The **Update** operation allows modifying an existing car's details, such as the `make`, `model`, `year`, and `price`.

### Example Code:

```php
<?php
// update.php
header('Content-Type: application/json');
require 'config.php';

$data = json_decode(file_get_contents('php://input'), true);

if (!$data || empty($data['id']) || empty($data['make']) || empty($data['model']) || empty($data['year']) || empty($data['price'])) {
    http_response_code(400);
    echo json_encode(['error' => 'ID, Make, Model, Year, and Price are required']);
    exit;
}

try {
    $updateResult = $collection->updateOne(
        ['_id' => new MongoDB\BSON\ObjectId($data['id'])],
        ['$set' => [
            'make' => $data['make'],
            'model' => $data['model'],
            'year' => $data['year'],
            'price' => $data['price']
        ]]
    );

    echo json_encode(['message' => 'Car updated successfully']);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' => 'Failed to update car', 'details' => $e->getMessage()]);
}
?>
