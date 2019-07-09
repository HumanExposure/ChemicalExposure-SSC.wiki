**SOP for categorizing products into PUCs**

In Factotum, products are able to be categorized into product use categories (PUCs) in multiple ways. An individual product can be categorized from it's product page (factotum.epa.gov/product/####). Or, products can be 'batch assigned' to a PUC (from the nav bar, navigate to Data curation/Bulk Assign Products to PUCs). 

Once a product is categorized into a PUC, each product can be tagged as having specific attributes. For example, Glade Fresh Scent Air Freshener Spray would be in the 'air freshener' PUC, with the specific product being tagged with the attribute 'spray.' Note that attributes are assigned to _products_ not to PUCs, however only certain subsets of attributes are _allowed_ for each PUC. We can always add more allowed attributes for a PUC, or new attributes in general. Please just let us know!

The latest version of PUCs, PUC definitions, and attributes are always accessible via the 'Download PUCs' button on the 'Get Data' page of Factotum. Each time you download this spreadsheet, the download will reflect the latest version of the PUC information. Alternatively, the PUC summary page (which includes definition, allowed attributes, and assumed attributes) can be accessed from the http://factotum.epa.gov/pucs/ page, by selecting the icon to the right in each row.

**Strategies for bulk assignment of products to PUCs**  
_Suggestions for how to search for products when doing bulk assignment of products. Note that when searching for a phrase (>1 word), currently the search results within the bulk assignment of products option will return only products which match the EXACT phrase (e.g. a search on 'spray paint' will return different products than a search on 'paint spray')_  
1. Search for keywords related to a PUC. Keywords can be words in the PUC itself, or words used in the PUC definition.  
2. Search on a brand name or manufacturer.  
3. Search on identified bigrams related to a PUC. (Bigrams here: L:\Lab\HEM\CPDat\PUCs\cat_strategies)
4. Browse the [HHPD](https://hpd.nlm.nih.gov/index.htm).  By browsing various higher level categories, you can see names of specific products in the HHPD which are assigned to that product category. Looking at example products within a product category may give you ideas of keywords to search for in our database, particularly for 'odd' PUCs or PUCs which you are not as familiar with.

**General rules for product to PUC assignment**
1. If you do not know what a product is, skip it! Do not assign it to a PUC.
2. If a product does not clearly fit into a refined PUC, you can always assign it to a higher-level, more general PUC.
3. With certain exceptions identified in PUC definitions, if a product is a combination product which does not fit into a refined PUC, place the product into a higher-level PUC.  
  - Note that multi-component kits are different than combination products; a multi-component kit includes multiple separate products, vs. a combination product is a single formulation intended to serve many purposes. Multi-component body care sets and craft kits each have their own identified PUC (Personal care/body care set; Arts and crafts & office supplies/general arts and crafts supplies/craft kit).   
  - Shampoo/conditioner combination products are specifically identified as included in the Personal care/hair styling and care/shampoo PUC  
  - Examples of combination products that would be put into a higher-level PUC, since they do not clearly fit into a single refined PUC  
    - Shampoo/conditioner/body wash 3 in 1 product --> 'Personal care'
    - Whitening mouthwash --> 'Personal care/dental care'


**Attributes**  
_Attributes are grouped into types: micro-environment, form, etc. Complete current set of attributes and definitions can be accessed via the Get Data page in Factotum. Up-to-date attribute definitions can also be viewed by hovering over an attribute within the application._ 

_Form attributes_   
* Aerosol - Product is sold in a pressurized container containing one or more propellants. The spray produced may consist of smaller droplets than the sprays created by pump sprayers and may be more inhalable
* Candle - Products made from wax and melted via combustion (flame)
* Cartridge - Product is a liquid or powder product enclosed in a cartridge for use in computer printers.
* Foam - Product is mixed with air or other gas during application or use.
* Foam spray - Product is formed into a foam during use as a result of its being sprayed.
* Gas - Gas products such as fuels for camping equipment.
* Gel - Product is a viscous liquid that is too thick to easily pour from a bottle. The material consists of a single phase where all components are dissolved in a single solvent.
* Granules
* Hose spray - Product is designed to be used in a hose-end sprayer.
* Hot melt - Product is intended to be used in a device that melts the product as part of the product application process.
* Impregnated sheets - Product is a fiber sheet impregnated with a solid (e.g., dryer sheets)
* Liquid - Product is readily poured from a container but may be applied using a brush or other device (includes sunscreen lotions).
* Paste - Product is a viscous liquid or semisolid that is too viscous to easily pour from a bottle. The material consists of multiple phases (oil, aqueous, solids) that has been mechanically mixed.
* Pods - Product consists of an oil, liquid, gel, powder or paste that is contained in a flexible plastic container. The container is designed to dissolve in water and release its contents. May be any shape. 
* Powder - Product is free-flowing and composed of small grains of solid product.
* Pump spray - Product is released as a spray by means of a hand powered device, consisting of a pump and a nozzle, that produces a stream or spray of droplets.
* Solid - Product has a fixed shape.
* Trap - Product is an adhesive designed for trapping insects or rodents
* Wipes - Product consists of a textile pad impregnated with an oil, liquid, gel, or paste.

_Micro-environment attributes_ 
* Exterior
* Interior
* In-Vehicle

_Specialty type attributes_
* Two-component - Product is sold as two components that are mixed prior to use.

_Child attribute_  
The child attribute can be used to tag any product which is specifically being marketed to individuals <18 years of age (e.g. deodorants and fragrances marketed to teens, toothpaste, make-up or nail polish marketed to children, etc). These products would be assigned to their standard PUC, but the product would be tagged with the 'child' attribute.

Please note that 'baby/infant' products are a separate retail segment, and thus have a small subset of their own PUCs. (e.g. Personal care/child specific/baby wash, baby shampoo, baby lotion)

Note that certain PUCs will have 'assumed' attributes. An assumed attribute will be an attribute that is _automatically_ applied to any product categorized into a certain PUC. For example, all products placed in the lawn fertilizer PUC will automatically be assigned the attribute 'exterior.' All products in a 'children's toys' PUC will automatically be assigned the attribute 'child.' The user will not need to take any action regarding assumed attributes. A list of assumed attributes applied for certain PUCs can be found on Factotum (coming soon!).

