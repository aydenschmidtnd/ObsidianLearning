```c
#include <stdio.h>

int swap (unsigned char num) {
    //Saves the highest bit in high nibble
    unsigned char temp = (num >> 4) & 0x88 | (num << 4) & 0x88;
    num = num & 0x77;
    unsigned char swapped_num = temp | num;
    
    return swapped_num;
}

int main() {
    unsigned char num = 167;
    unsigned char swapped_num = swap(num);
}
```

