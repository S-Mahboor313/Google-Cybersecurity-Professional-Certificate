# Automating Cybersecurity Tasks with Python: Allow List Updates

## Scenario
As a security professional at a healthcare company, I needed to regularly update `allow_list.txt`, a file controlling employee access to restricted content based on IP addresses. To improve efficiency and reduce human error, I developed a Python algorithm to automate the revocation of unauthorized IP addresses.

## Tasks
* **File Handling:** Opened and read the contents of `allow_list.txt` into memory using Python's `with open()` statement.
* **Data Parsing:** Converted the imported string data into an iterable list of individual IP addresses using `.split()`.
* **Automated Filtering:** Implemented a `for` loop with conditional logic to cross-reference and remove revoked IP addresses found in a predefined `remove_list.txt`.
* **File Updating:** Joined the revised list back into a newline-separated string using `.join()` and overwrote the original file to enforce updated access controls.
