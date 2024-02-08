 Created this project using Avalonia TreeView Control . this is a solution for TreeView control to schedule meeting for different departments and employees in departments. 

each level we want to track a name and for the meeting  we need a collection of Departments. Let’s create our basic model classes. In the Model folder create a Meeting.cs file and a Department.cs to capture these classes. We use the ObservableCollection . These classes look like 

namespace AvaloniaTreeView.Models
{

    public class Department
    {
        public string DepartmentName { get; set; }
    }

}


 public class Meeting
    {
        public string MeetingName { get; set; }

        public ObservableCollection<Department> Departments { get; }
        
    }

The top level Meetings are populated from  ViewModel 


public class MainWindowViewModel : ViewModelBase
    {
        public ObservableCollection<Meeting> ScheduledMeetings { get; }

        public MainWindowViewModel()
        {
            ScheduledMeetings = new ObservableCollection<Meeting>(FillLeague());
        }
}

With ViewModel data Collection TreeView bound to our ViewModel ScheduledMeetings 


 <Design.DataContext>
        <vm:MainWindowViewModel />
    </Design.DataContext>

    <TreeView Items="{Binding ScheduledMeetings}">
        <TreeView.DataTemplates>
            <TreeDataTemplate DataType="models:Meeting" ItemsSource="{Binding Departments}">
                <TextBlock Foreground="Red" Text="{Binding MeetingName}" />
            </TreeDataTemplate>
            <TreeDataTemplate DataType="models:Department" ItemsSource="{Binding Eployees}">
                <TextBlock Foreground="Green" Text="{Binding DepartmentName}" />
            </TreeDataTemplate>
            <TreeDataTemplate DataType="models:Employee" ItemsSource="{Binding Eployees}">
                <TextBlock Text="{Binding Name}" />
            </TreeDataTemplate>    
            <DataTemplate DataType="models:Manager">
                <TextBlock Text="{Binding ProperName}" />
            </DataTemplate>    
            <DataTemplate>
                <TextBlock Text="{Binding}" />
            </DataTemplate>
        </TreeView.DataTemplates>
    </TreeView>


![image](https://github.com/robinsonjoosa/CSharpAvaloniaControls/assets/101113255/a5a391a9-01a9-426a-9f6a-1cfa7377573c)


