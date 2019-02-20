Python 2.7

# Operations on files and lists

## Get all lines from file, sort them and save to sifferent file

    file = open("D:\name.txt")
    tiles = file.readlines()
    file.close()
    tiles.sort()
    file = open("D:\name_result.txt", "w")
    file.writelines(tiles)
    file.close()
