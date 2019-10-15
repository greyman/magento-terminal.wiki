
“As an Admin - I want to the ability for a customer to download a CSV file of all the items
that are currently in their cart and this feature can be enabled or disabled as needed by
the Admin.”

### Step 1.
In the existing Terminal class `RichardGrey\CheckoutTerminal\Model\Terminal` create a new public method 
`public function getCartDownload(){}`. This will be the pubic API for downloading the CSV File.

### Step 2.
To create, store and manipulate our CSV file, we need to make use of the following dependencies:
`\Magento\Framework\App\Response\Http\FileFactory,
 \Magento\Framework\File\Csv,
 \Magento\Framework\App\Filesystem\DirectoryList` These can be injected in through our constructor and assigned to their respective local properties.
``` private $_pricingRepository;
    private $_fileFactory;
    private $_csvProcessor;
    private $_directoryList;
    /**
     * Terminal constructor.
     * Instantiate a Totals object to store the terminals total data.
     */
    public function __construct(
        Totals $totals,
        ProductPricingRepository $pricingRepository,
        \Magento\Framework\App\Response\Http\FileFactory $fileFactory,
        \Magento\Framework\File\Csv $csvProcessor,
        \Magento\Framework\App\Filesystem\DirectoryList $directoryList
    )
    {
        $this->_totals = $totals;
        $this->_pricingRepository = $pricingRepository;
        $this->_fileFactory = $fileFactory;
        $this->_csvProcessor = $csvProcessor;
        $this->_directoryList = $directoryList;
    }
```

### Step 3.
Next we need to define where to store the file and its name. The most practical place to store the file will be in the /var directory, so we need to define its location on the server. To do this we can make use the  `\Magento\Framework\App\Filesystem\DirectoryList` dependency which we have to give us the correct path to /var.

To do this add the following to our new method: 
```
$fileName = 'basket_items.csv'; //The filename
$filePath = $this->_directoryList->getPath(\Magento\Framework\App\Filesystem\DirectoryList::VAR_DIR)
            . "/" . $fileName; //The path
```
### Step 4.
To process the items in the basket into a CSV file we can use `$this->_totals->getItems()` to return our current items. We then pass this into our CSV processor along with some delimiter and enclosure options as well as the storage path we defined earlier. To do this add the following to our method:
```
$this->_csvProcessor
     ->setDelimiter(';')
     ->setEnclosure('"')
     ->saveData(
         $filePath,
         $this->_totals->getItems()
      );
```
### Step 5.
Once the file has been saved to the server we need to output it to the user. This is achieved for returning the following as an octet-stream.
```
return $this->_fileFactory->create(
            $fileName,
            [
                'type' => "filename",
                'value' => $fileName,
                'rm' => true,
            ],
            \Magento\Framework\App\Filesystem\DirectoryList::VAR_DIR,
            'application/octet-stream'
        );
```
This completes the functionality, however we now need to be able to switch this feature "on" and "off" in the Magento Admin panel.

### Step 5.
Create a config file in the existing module `etc/config.xml` and add the following content.
```
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Store:etc/config.xsd">
    <default>
        <cartitems>
            <allow_csv_download>
                <enabled>0</enabled>
            </allow_csv_download>
        </cartitems>
    </default>
</config>
```
This will define the configuration entity for allowing our csv file to be downloaded.
### Step 5.
We need our method to know whether downloads are allowed, so we need to pass the config value into the class. To do this we need to inject the following through our constructor: `\Magento\Framework\App\Config\ScopeConfigInterface $scopeConfig` and assign it to the $_scopeConfig property. We can then use this to create a private method which we can use to define if CSV downloads are allowed.
```
private function allowCartDownload()
{
   return $this->_scopeConfig->getValue('cartitems/general/allow_download', \Magento\Store\Model\ScopeInterface::SCOPE_STORE);
}
```
We can now use this to throw an `AuthorizationException` exception if this option is switched off by adding the following to the top of our `getCartDownload` method.
```
if(! $this->allowCartDownload()){
    throw new \Magento\Framework\Exception\AuthorizationException(__('Not Authorised - please contact your admin'));
}
```
### Step 5.
Finally so the admin can change the config setting we need to create a `etc/adminhtml/system.xml` file to define the UI selector dropdown under `Stores -> Configuration`.
Add the following content:
```
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Config:etc/system_file.xsd">
    <system>
        <tab id="Terminal" translate="label" sortOrder="10">
            <label>Terminal</label>
        </tab>
        <section id="cartitems" translate="label" type="text" sortOrder="10" showInDefault="1" showInWebsite="1" showInStore="1">
            <class>separator-top</class>
            <label>Cart Item download</label>
            <tab>Terminal</tab>
            <resource>RichardGrey_CheckoutTerminal::checkout_terminal_config</resource>
            <group id="api" translate="label" type="text" sortOrder="0" showInDefault="1" showInWebsite="1" showInStore="1">
                <label>CSV Download</label>
                <field id="allow_csv_download" translate="label" type="select" sortOrder="1" showInDefault="1" showInWebsite="1" showInStore="1">
                    <label>Allow customer to download CSV</label>
                    <source_model>Magento\Config\Model\Config\Source\Yesno</source_model>
                </field>
            </group>
        </section>
    </system>
</config>
```
Flush the cache and the option will now be available under `Stores -> Configuration -> Terminal`

