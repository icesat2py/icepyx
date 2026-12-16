.. _cheatsheet_label:

icepyx Cheatsheet
=================

A one-page reference for the most common icepyx tasks.
The example notebooks, starting with :doc:`../example_notebooks/IS2_data_access`, explain each step in more detail.

Install and import
------------------

.. code-block:: shell

    mamba install icepyx     # or: pip install icepyx

.. code-block:: python

    import icepyx as ipx

Log in to NASA Earthdata
------------------------

Searching needs no login. Ordering, downloading, ``show_custom_options()`` and reading
data from the cloud need a free `NASA Earthdata login <https://urs.earthdata.nasa.gov>`_.
icepyx asks for it when it is first needed, through `earthaccess <https://earthaccess.readthedocs.io>`_.
You can also set the ``EARTHDATA_USERNAME`` and ``EARTHDATA_PASSWORD`` environment variables,
or keep your credentials in a ``.netrc`` file.

Search for data
---------------

.. code-block:: python

    reg = ipx.Query("ATL06", [-55, 68, -48, 71], ["2019-02-20", "2019-02-28"])

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Argument
     - What you can pass
   * - product
     - ICESat-2 product short name, e.g. ``"ATL03"``, ``"ATL06"``
   * - spatial extent
     - bounding box ``[lon_min, lat_min, lon_max, lat_max]``,
       polygon ``[(lon, lat), (lon, lat), ...]``,
       or a path to a ``.shp``, ``.gpkg`` or ``.kml`` file
   * - date range
     - ``["YYYY-MM-DD", "YYYY-MM-DD"]``, ``["YYYY-DOY", "YYYY-DOY"]``
       or ``{"start_date": ..., "end_date": ...}`` (datetimes or strings)
   * - optional
     - ``start_time="00:00:00"``, ``end_time="23:59:59"``, ``version="007"``,
       ``cycles=["03", "04"]``, ``tracks=["0849"]``

Look at your query
------------------

.. code-block:: python

    reg.product, reg.product_version
    reg.dates, reg.spatial_extent, reg.cycles, reg.tracks
    reg.visualize_spatial_extent()   # map of the area
    reg.product_summary_info()       # product metadata
    reg.latest_version()

Find granules (data files)
--------------------------

.. code-block:: python

    reg.avail_granules()                      # metadata of every granule found
    reg.avail_granules(ids=True)              # [[granule names]]
    reg.avail_granules(cycles=True)           # [[orbital cycle of each granule]]
    reg.avail_granules(tracks=True)           # [[reference ground track of each granule]]
    reg.avail_granules(ids=True, cloud=True)  # [[granule names], [cloud (s3) urls]]

Browse variables
----------------

.. code-block:: python

    reg.variables.avail()                       # all variable paths of the product
    ipx.Variables(product="ATL06").avail()      # without a query
    ipx.Variables(path="my_file.h5").avail()    # from a local file

Orders always contain every variable (variable subsetting isn't available for ICESat-2).
You choose the variables to load when you read the files (see below).

Order and download
------------------

.. code-block:: python

    reg.show_custom_options()           # subsetting options for the product
    reg.download_granules("./data")     # order, wait, and download (subset by default)

    order = reg.order_granules()        # or step by step
    order.status()
    order.download_granules("./data")

Subsetting cuts the granules to your area and time. To get whole granules, pass ``subset=False``
to ``order_granules``, or to ``download_granules`` on a query with no order yet.

Read data into xarray
---------------------

.. code-block:: python

    reader = ipx.Read("./data")         # a file, a folder, a glob string or a list
    reader.product, reader.filelist
    reader.variables.avail()
    reader.variables.append(var_list=["h_li", "latitude", "longitude"],
                            beam_list=["gt1l"], keyword_list=["land_ice_segments"])
    reader.variables.append(defaults=True)   # or a default set
    reader.variables.wanted                  # what is selected
    reader.variables.remove(all=True)        # start over
    ds = reader.load()

All files given to one ``Read`` must be the same product.

To read straight from the cloud, give ``ipx.Read`` an s3 url, e.g.
``reg.avail_granules(ids=True, cloud=True)[1][0]``. This only works from AWS in the
``us-west-2`` region; elsewhere you get a permission error, so download the files instead.

Combine with other datasets (QUEST)
-----------------------------------

.. code-block:: python

    q = ipx.Quest([-154, 30, -143, 37], ["2022-04-18", "2022-04-19"])
    q.add_icesat2("ATL03")
    q.add_argo(params=["temperature"])
    q.search_all()
    q.download_all("./quest_data")      # ICESat-2 files go to the folder, Argo data stays in memory
    q.save_all("./quest_data")          # writes the Argo data there too

See :ref:`the list of datasets QUEST supports <quest_supported_label>`.
