### ABBarcodeScanner
You must be sure to add a camera usage description to your project's plist, otherwise you will not
be able to scan a barcode. 

![camera access setting](https://github.com/albebaubles/ABControls/blob/master/docs/img/cameraAccess.png "plist camera usage statement")


Next step is to drop a UIView object onto your view, and change the class type to ABBarcodeScanner

![set class]( https://github.com/albebaubles/ABControls/blob/master/docs/img/abbarcodeSetClass.png )


Now your view should indicate it's a barcode scanner<br />

![set class](https://github.com/albebaubles/ABControls/blob/master/docs/img/ABBarcodeScanner.png )

Now all that is left to do is wire the delegate, set the allowed barcode types 
(default is all == nil) and you are off and running.  Note the camera turns on
immediately for this control.  No implementation for turning it off/on exists at this time.

    @IBOutlet weak var barcodeScanner : ABBarcodeScanner!

    barcodeScanner.delegate = self

    @objc func didReceiveBarcode(_ code : ABBarCode) {
        NSLog("code value \(code.data)")
        NSLog("code type \(code.type)")
    }

To create a barcode image its as simple as

    let barcodeImage = ABBarCode.init("CICode128BarcodeGenerator", "01171811182118061-05").image()