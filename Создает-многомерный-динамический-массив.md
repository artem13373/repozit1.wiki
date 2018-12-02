int** createArray(int height, int width, int** &arr1)
{

	arr1 = new int*[height];
	for (int i = 0; i < height; i = i + 1)
	{
		arr1[i] = new int[width];
	}

	return arr1;
}