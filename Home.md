Welcome to the SinglePagePDF wiki!

25 April 2015 - Project Created On GitHub

26 June 2015 - Added documentation

08 July 2015 - Added the first modification to the Wiki

=====================================================================================

As mentioned in the readme file I have completed the modification to the program needed to output all the text within a text box as a PDF file.

The first change we need to make is to place the text we wish to output into a textbox control on the main form.

        public Form1()
        {
            InitializeComponent();

            // Initialize the List and dictionary
            ListOfByteArrays = new List<byte[]>();
            dictionary1 = new SortedDictionary<int, int>();

            Add_text_to_textbox();

        }

here this is accomplished by adding a single method call to **Add_text_to_textbox** in the constructor 

        private void Add_text_to_textbox()
        {
            textBox1.AppendText("Lorem ipsum");

            textBox1.AppendText("\r\n");
            textBox1.AppendText("\r\n");

            textBox1.AppendText("\t");
            textBox1.AppendText("Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nullam "
            + "justo felis, viverra at dictum eu, gravida a nisl. Quisque in justo ante. Proin "
            + "dictum, augue non egestas ultricies, lorem mi scelerisque est, a lobortis nisl "
            + "diam a leo. Pellentesque habitant morbi tristique senectus et netus et malesuada "
            + "fames ac turpis egestas. Etiam ultricies posuere urna ac semper. Etiam nisi arcu, "
            + "gravida id auctor vitae, lacinia vel felis. In elementum mauris erat, at ultrices "
            + "mi tristique nec. Proin facilisis ligula tellus, ut tristique sem sagittis in. "
            + "Quisque tincidunt eget dolor quis porttitor. Aenean ac mollis metus. Aliquam "
            + "pulvinar fermentum odio lobortis blandit. Nullam auctor ultricies mi, in efficitur purus.");
            
            textBox1.AppendText("\r\n");
            textBox1.AppendText("\r\n");

            textBox1.AppendText("        ");
            textBox1.AppendText("Praesent a risus mattis, lobortis lacus sed, imperdiet dui. "
            + "Vestibulum gravida ultricies vehicula. Maecenas interdum erat sed finibus lobortis. "
            + "Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos "
            + "himenaeos. Mauris nec dapibus ex, id lobortis risus. Nunc congue erat eu ipsum "
            + "imperdiet, in porttitor eros dignissim. Vestibulum egestas, diam ac euismod maximus, "
            + "augue ex facilisis enim, nec sagittis urna magna in velit. Pellentesque dapibus varius "
            + "tellus ac tincidunt. Cras placerat, nisl ac elementum convallis, nulla enim iaculis "
            + "nulla, a vulputate est metus in felis. Vivamus tempor enim ut arcu luctus, et varius neque tincidunt.");

        }


Note that this method simply appends two lines with a few blank lines to make it a bit easier to read. Since the textbox control should be using word wrap and be anchored to the main form, the length of each line displayed in the textbox control will change with the size of the form. 

Also note two different ways of placing a paragraph indent at the beginning of each line. As we will see later on, one of these methods will pass through to the PDF the other (the tab /t) will not

Now that we have some text to process we will change the inner loop within **Add_First_Page_Text_Layout_To_List** to accomplish our desired result.

changing this section

            for (int i = 1; i <= number_of_lines; i++)  // number of lines
            {
                // line seperation                
                stream_text_for_page = stream_text_for_page + "0 -" + line_spacing.ToString() + " Td ";
                // line content
                stream_text_for_page = stream_text_for_page + "(Line Number " + i.ToString().PadLeft(2, ' ') + ") Tj " + nl;
            }

to this one

            // Get the lines to print from the text box
            var lines_from_textbox = new List<string>();
            for (int line = 0; ; line++)
            {
                var start = textBox1.GetFirstCharIndexFromLine(line);
                if (start < 0) break;
                var end = textBox1.GetFirstCharIndexFromLine(line + 1);
                if (end == -1 || start == end) end = textBox1.Text.Length;
                lines_from_textbox.Add(textBox1.Text.Substring(start, end - start));
            }

            // iterate through up to 79 lines adding them to the page
            int i = 1;
            foreach (string item in lines_from_textbox) // number of lines
            {
                // line seperation                
                stream_text_for_page = stream_text_for_page + "0 -" + line_spacing.ToString() + " Td ";
                // line content
                stream_text_for_page = stream_text_for_page + "(" + item + ") Tj " + nl;
                i = i + 1;

                if (i >= number_of_lines) break;
            }

The complete method (included to aid in cut and paste)


        // ========================================================================================
        // Object 6 - First page

        private int Add_First_Page_Text_Layout_To_List(int object_counter, int page_width, int page_height, ref List<byte[]> listofbytes)
        {
            // Option 2 a loop demonstrating writing 79 lines to the file
            int vertical_position = 793;
            int horzontal_position = 10;
            int font_point_size = 9;
            int line_spacing = 10;
            int number_of_lines = 79;
    
            
            
            string stream_text_for_page = "";
            stream_text_for_page = stream_text_for_page + "BT " + nl;
            // font size
            stream_text_for_page = stream_text_for_page + "/F0 " + font_point_size.ToString() + " Tf " + nl; ;
            stream_text_for_page = stream_text_for_page + horzontal_position.ToString() + " " + vertical_position.ToString() + " Td " + nl;

            // Get the lines to print from the text box
            var lines_from_textbox = new List<string>();
            for (int line = 0; ; line++)
            {
                var start = textBox1.GetFirstCharIndexFromLine(line);
                if (start < 0) break;
                var end = textBox1.GetFirstCharIndexFromLine(line + 1);
                if (end == -1 || start == end) end = textBox1.Text.Length;
                lines_from_textbox.Add(textBox1.Text.Substring(start, end - start));
            }

            // iterate through up to 79 lines adding them to the page
            int i = 1;
            foreach (string item in lines_from_textbox) // number of lines
            {
                // line seperation                
                stream_text_for_page = stream_text_for_page + "0 -" + line_spacing.ToString() + " Td ";
                // line content
                stream_text_for_page = stream_text_for_page + "(" + item + ") Tj " + nl;
                i = i + 1;

              //  if ((i > 3) && (i <number_of_lines)) break;

                if (i >= number_of_lines) break;
            }

            stream_text_for_page = stream_text_for_page + "ET " + nl;

            listofbytes.Add(System.Text.Encoding.UTF8.GetBytes(object_counter.ToString() + " 0 obj" + nl));
            listofbytes.Add(System.Text.Encoding.UTF8.GetBytes("<</Length " 
                + (stream_text_for_page.Length + 1).ToString() + ">>" + nl));
            listofbytes.Add(System.Text.Encoding.UTF8.GetBytes("stream" + nl));
            listofbytes.Add(System.Text.Encoding.UTF8.GetBytes(stream_text_for_page + nl));
            listofbytes.Add(System.Text.Encoding.UTF8.GetBytes("endstream" + nl));
            listofbytes.Add(System.Text.Encoding.UTF8.GetBytes("endobj" + nl));
            return Get_List_Of_Bytes_Total_Count(listofbytes);
        }

        // ========================================================================================


Note how when changing the horizontal space of the textbox by resizing the form, what lines we see are the lines we print. The best way to see this is to simply run the program multiple times.
