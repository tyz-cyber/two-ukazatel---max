# two-ukazatel---max


let array = [1, 6, 8, 2, 9, 0];

for (let left = 0; left < array.length - 1 ; left++) {
   let maxIndex = left;
   for (let right = left + 1; right < array.length; right++) {
      if (array[right] > array[maxIndex]) {
            maxIndex = right
      }
        
   }
     [array[left], array[maxIndex]] = [array[maxIndex], array[left]]

};
   
console.log(array);
