# Usage
Initialize application by calling "new NodeView(args)" with command line arguments in your main method.
BioImage b = BioImage.OpenFile("file");
ImageView v = new ImageView(b);
ZCT cord = v.GetCoordinate();
ROI r = ROI.CreatePoint(cord, 0, 0);
//Usage of Graphics class for 16 & 48 bit images.
Graphics g = Graphics.FromImage(b.Buffers[0]);
g.pen = new Pen(new ColorS(ushort.MaxValue, ushort.MaxValue, ushort.MaxValue),10,b.bitsPerPixel);
g.DrawLine(0,0,100,100);
g.Dispose();
v.UpdateImage();
v.UpdateView();