'''C#

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace BrendanTestModule
{
    public class BrendanTestModule : XTMF.IModelSystemTemplate
    {
        public string InputBaseDirectory
        {
            get; set;
        }

        public string Name
        {
            get
            {
                return "Brendan Test Module";
               
            }
            set { }

            
        }

        public string OutputBaseDirectory
        {
            get; set;
        }

        public float Progress
        {
            get; set;
        }

        [XTMF.SubModelInformation()]
        public XTMF.ISelfContainedModule  Child;

        [XTMF.SubModelInformation()]
        public XTMF.ISelfContainedModule   Child2;

        [XTMF.SubModelInformation()]
        public XTMF.ISelfContainedModule  Child3;

        public Tuple<byte, byte, byte> ProgressColour
        {
            get
            {
                return new Tuple<byte, byte, byte>(0, 0, 150);
            }
        }

        public bool ExitRequest()
        {
            return true;
        }

        public bool RuntimeValidation(ref string error)
        {
            return true;
        }

        public void Start()
        {
            Console.WriteLine("Brendan Test Module start.");
        }
    }
}

'''