 Created this project using Avalonia TreeView Control . this is a solution for TreeView control to schedule meeting for different departments and employees in departments. 

each level we want to track a name and for the meeting  we need a collection of Departments. Let’s create our basic model classes. In the Model folder create a Meeting.cs file and a Department.cs to capture these classes. We use the ObservableCollection . These classes look like 

namespace AvaloniaTreeView.Models
{

    public class Department
    {
        public string DepartmentName { get; set; }
    }

}
