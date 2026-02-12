# XML-Web-Scraping-Data-Extraction-using-Python
Built a Python-based web scraping module to fetch, parse, and convert XML data from online sources into structured tabular format. Implemented automated data extraction using requests and xml.etree. ElementTree, and transformed XML nodes into clean, analyzable datasets using Pandas. 
import requests
import xml.etree.ElementTree as ET
import pandas as pd

def fetch_xml(url):
    """
    Fetch XML content from a URL and parse it.
    Returns the root element of the XML.
    """
    response = requests.get(url)
    response.raise_for_status()  # raise error if request failed
    root = ET.fromstring(response.content)
    return root

def xml_to_table(root, element_name):
    """
    Convert XML elements to a Pandas DataFrame.
    - root: the root element of the XML
    - element_name: the tag name of repeated elements to extract (e.g., 'book', 'food')
    """
    data = []
    for elem in root.findall(element_name):
        item = {child.tag: child.text for child in elem}
        data.append(item)
    
    df = pd.DataFrame(data)
    return df

# Example usage
if __name__ == "__main__":
    url = "https://gist.githubusercontent.com/Ram-N/5189462/raw/books.xml"  # replace with any XML URL

    root = fetch_xml(url)
    
    # Convert XML elements (like <book>) to table
    df = xml_to_table(root, element_name="book")
    print(df)
    
    # Optional: save to CSV
    # df.to_csv("output.csv", index=False)
