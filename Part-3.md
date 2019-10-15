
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
 \Magento\Framework\App\Filesystem\DirectoryList` These can be injected in through our constructor and assigned to some local properties.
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
Next we need to define where to store the file and its name. The most practical place to store the file will be in the /var directory, so we need to define its location on the server. To do this we can make use of Magento's `\Magento\Framework\App\Filesystem\DirectoryList` class to give us the correct path. This will need to be injected into our Terminal class so we can call the so Add the following to the new method:
`$fileName = 'basket_items.csv';
 $filePath = $this->_directoryList->getPath(\Magento\Framework\App\Filesystem\DirectoryList::VAR_DIR)
            . "/" . $fileName;`

