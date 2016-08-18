# Frequently Asked Questions

<dl>
  <dt>Where can I find data?</dt>
  <dd>
    The primary place to find data is <a href="http://data.ioos.us/">data.ioos.us</a>
  </dd>

  <dt>How can I register my data?</dt>
  <dd>
    At <a href="http://registry.ioos.us/">registry.ioos.us</a> you can register
    for an account. After the account has been reviewed you will be granted the
    ability to register harvest endpoints and review data submissions to the
    IOOS Catalog. 
  </dd>

  <dt>How long does it take to harvest?</dt>
  <dd>
    Using the registry user interface you can immediately harvest data into the
    registry and see any processing errors. The IOOS Catalog which runs on CKAN
    will download all datasets from the registry daily. However, an
    administrator can manually harvest if need be.
  </dd>

  <dt>I put my data in a WAF, but it isn't showing up in the catalog</dt>
  <dd>
    The most likely reason is that there are parsing errors. You can see any
    errors in the registry. If the XML document is formatted incorrectly or
    missing critical data then the dataset can't be displayed in CKAN.

    There is also a chance that when the registry attempted to harvest the XML
    documents, there was a network interruption. This information is also
    available on the registry.
  </dd>
</dl>

