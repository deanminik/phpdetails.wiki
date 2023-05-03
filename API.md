## Example of basic API 

https://github.com/deanminik/phpdetails/commit/57100aeed8975fd3ef48731bb0ea24e4e0df60eb

![image](https://user-images.githubusercontent.com/43184649/222941257-87272825-92c1-4eb2-b05f-495cd7d4e2c9.png)

![image](https://user-images.githubusercontent.com/43184649/222941275-fa9b686f-d1e6-4737-a01a-d2833a0c64e0.png)

## API with parameter

![Untitled design(1)](https://user-images.githubusercontent.com/43184649/222942964-4720cc33-54c7-43bf-9dfe-b4b75ad09371.gif)

https://github.com/deanminik/phpdetails/commit/973702a252887e66486695be41a3356ab291a4a3?diff=split

## CONSUME AN API
```
<?php
// Set the URL of the API endpoint
$url = 'https://dog.ceo/api/breeds/image/random';

// Initialize a cURL session
$curl = curl_init();

// Set the URL to be fetched by the cURL session
curl_setopt($curl, CURLOPT_URL, $url);

// Return the response as a string instead of outputting it directly
curl_setopt($curl, CURLOPT_RETURNTRANSFER, true);

// Execute the cURL session and get the response
$response = curl_exec($curl);

// Check if there was an error during the cURL session
if ($response === false) {
    $error = curl_error($curl);
    curl_close($curl);
    throw new Exception($error);
}

// Decode the JSON response into an associative array
$json = json_decode($response, true);

// Check if there was an error during the JSON decoding
if (json_last_error() !== JSON_ERROR_NONE) {
    throw new Exception('Invalid JSON: ' . json_last_error_msg());
}

// Output the value of the "message" property of the JSON response
echo $json['message'];
```