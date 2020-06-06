using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using Microsoft.MixedReality.Toolkit.Utilities.Solvers;
using Microsoft.MixedReality.Toolkit.UI;

public class ActivateObjectPlacement : MonoBehaviour
{
    // Start is called before the first frame update
    public TapToPlace tapToPlace; 
    [System.Serializable]
    public struct ObjecPlacer
    {
        public Interactable buttonInteractable;
        public GameObject connetedGO;
    }

    public ObjecPlacer[] objectPlacer;

    void Start()
    {
        for (int i = 0; i < objectPlacer.Length; i++)
        {
            int closureIndex = i;
            objectPlacer[closureIndex].buttonInteractable.OnClick .AddListener(() => TaskOnClick(closureIndex));
           
        }
        // ...
      
    }
    public void TaskOnClick(int buttonIndex)
    {
        Debug.Log("You have clicked the button #" + buttonIndex);
           objectPlacer[buttonIndex].connetedGO.GetComponent< TapToPlace>().AnchorMe();
    }
    // Update is called once per frame
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.P))
        {
            tapToPlace.AnchorMe();
        }
    }
}
