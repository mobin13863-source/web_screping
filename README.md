import requests
import bs4
import urllib.parse
import time


headers2 = {
    "User-Agent": "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv: 146.0) Gecko/20100101 Firefox/146.0"
}  # Headers to simulate a browser (User-Agent) so the site doesn’t block the request


# Function to get the first book of an author from Goodreads
def show_one_book(name):
    # Encode the author’s name for safe use in a URL
    name = urllib.parse.quote_plus(name)

    # Base URL of Goodreads
    urlbase = "https://www.goodreads.com"

    # Send request to Goodreads to search for the author
    goodreads = requests.get(
        urlbase
        + "/search?utf8=✓&search_type=books&search%5Bfield%5D=author&q="
        + str(name),
        headers=headers2,
    )
    # Parse the HTML content with BeautifulSoup
    page = bs4.BeautifulSoup(goodreads.content, "html.parser")

    # Find the first book link in the search results
    firstbookurl = page.find("a", class_="bookTitle")

    if firstbookurl:
        firstbookurl = firstbookurl["href"]
        # If found, print the full URL of the book
        print(urlbase + firstbookurl)
    else:
        # If no book is found
        print("not find")
        print(name)



# Headers for Wikipedia request
headers = {
    "User-Agent": "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv: 146.0) Gecko/20100101 Firefox/146.0"
}  # i write the User_Agent i say I'm a kind of browser broser


# Get the content of the Wikipedia page listing authors by name (letter M)
addres = requests.get(
    "https://en.wikipedia.org/wiki/List_of_authors_by_name:_M", headers=headers
).content

# Parse the HTML content
data = bs4.BeautifulSoup(addres, "html.parser")

# Select all links inside the author list section
choes = data.select(".div-col a")  # i select that text in code html

# Loop through the first 10 authors
for writer in choes[:10]:
    writer_text = writer.string  # Extract the text (author’s name)
    if writer_text.lower().startswith("m"):  # If the name starts with 'M'
        show_one_book(writer_text)  # Show the first book of the author from Goodreads
        time.sleep(4)  # Pause for 1 second between requests to avoid being blocked
