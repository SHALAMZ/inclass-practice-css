<script></script>
<template>
    <div class="min-h-screen bg-slate-200 flex justify-center items-start py-10">
        <div class="w-[1200px] bg-gray-100 rounded-3xl p-10">
            <div class="flex justify-end gap-10  mb-10">
                <p class="cursor-pointer hover:text-black">Vector</p>
                <p class="cursor-pointer hover:text-black">Illustrations</p>
                <p class="cursor-pointer hover:text-black">Images</p>
                <p class="cursor-pointer hover:text-black">Icons</p>
            </div>
            <div class="flex justify-between">
                <div class="ml-10 flex relative w-80">
                    <input type="text" class=" cursor-pointer border-b border-gray-300 w-80 text-gray-500 pl-3"
                        placeholder="Search">
                    <img  src="../img/search.png" alt="" class=" cursor-pointer w-7 h-7 absolute right-0 bottom-2">
                </div>
                <button class="cursor-pointer bg-black text-white rounded-md px-8 py-3 hover:bg-white hover:text-black">Upload</button>
            </div>
            <div class="grid grid-cols-3 gap-5 mt-10">
                <img src="../img/pic1.jpg" alt="" class="w-150 h-50 object-cover">
                <img src="../img/pic2.jpg" alt="" class="w-150 h-50 object-cover">
                <img src="../img/pic3.jpg" alt="" class="w-150 h-50 object-cover">
                <img src="../img/pic4.jpg" alt="" class="w-150 h-50 object-cover">
                <img src="../img/pic5.jpg" alt="" class="w-150 h-50 object-cover">
                <img src="../img/pic6.jpg" alt="" class="w-150 h-50 object-cover">
            </div>
        </div>
    </div>
</template>
<style scoped></style>