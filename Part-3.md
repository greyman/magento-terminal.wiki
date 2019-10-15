
“As an Admin - I want to the ability for a customer to download a CSV file of all the items
that are currently in their cart and this feature can be enabled or disabled as needed by
the Admin.”

### Step 1.
In the existing Terminal class `RichardGrey\CheckoutTerminal\Model\Terminal` create a new public method 
`public function getCartDownload(){}`. This will be the pubic API for downloading the CSV File.

